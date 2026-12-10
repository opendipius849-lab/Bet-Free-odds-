const express = require("express");
const { Pool } = require("pg");
const path = require("path");

const app = express();
const PORT = process.env.PORT || 3000;
const ODDS_API_KEY = process.env.ODDS_API_KEY || "";
const API_SPORTS_KEY = process.env.API_SPORTS_KEY || "";
const YOUTUBE_API_KEY = process.env.YOUTUBE_API_KEY || "";
const ODDS_API_BASE = "https://api.the-odds-api.com/v4";
const FOOTBALL_API_BASE = "https://v3.football.api-sports.io";
const YOUTUBE_API_BASE = "https://www.googleapis.com/youtube/v3";
const pool = process.env.DATABASE_URL
  ? new Pool({
      connectionString: process.env.DATABASE_URL,
      ssl: process.env.DATABASE_URL.includes("localhost") ? false : { rejectUnauthorized: false }
    })
  : null;

app.use(express.json());
app.use(express.static("public"));
let memorySnapshots = [];

// Small in-memory cache and per-IP throttle for YouTube searches.
const youtubeCache = new Map();
const youtubeRequests = new Map();
const YOUTUBE_CACHE_MS = 2 * 60 * 1000;
const YOUTUBE_RATE_WINDOW_MS = 60 * 1000;
const YOUTUBE_RATE_LIMIT = 20;

async function initDb() {
  if (!pool) return;
  await pool.query(`
    CREATE TABLE IF NOT EXISTS odds_snapshots (
      id BIGSERIAL PRIMARY KEY, event_id TEXT NOT NULL, sport_key TEXT NOT NULL,
      event_name TEXT NOT NULL, commence_time TIMESTAMPTZ, bookmaker TEXT NOT NULL,
      market TEXT NOT NULL, outcome TEXT NOT NULL, point NUMERIC, price NUMERIC NOT NULL,
      captured_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
    );
    CREATE INDEX IF NOT EXISTS odds_snapshots_lookup
      ON odds_snapshots(event_id, bookmaker, market, outcome, point, captured_at DESC);
  `);
}

function requireOddsKey(res) {
  if (!ODDS_API_KEY) {
    res.status(503).json({ error: "Odds API key not configured", help: "Add ODDS_API_KEY in Render for The Odds API." });
    return false;
  }
  return true;
}
function requireSportsKey(res) {
  if (!API_SPORTS_KEY) {
    res.status(503).json({ error: "API-Sports key not configured", help: "Add API_SPORTS_KEY in Render, then redeploy the service." });
    return false;
  }
  return true;
}
function requireYouTubeKey(res) {
  if (!YOUTUBE_API_KEY) {
    res.status(503).json({
      error: "YouTube search is not configured yet.",
      help: "Add YOUTUBE_API_KEY in Render Environment, then redeploy the service."
    });
    return false;
  }
  return true;
}

async function oddsFetch(apiPath) {
  const separator = apiPath.includes("?") ? "&" : "?";
  const response = await fetch(`${ODDS_API_BASE}${apiPath}${separator}apiKey=${encodeURIComponent(ODDS_API_KEY)}`);
  const body = await response.json().catch(() => ({}));
  if (!response.ok) { const error = new Error(body.message || `Odds provider returned HTTP ${response.status}`); error.status = response.status; throw error; }
  return { body, headers: response.headers };
}

async function sportsFetch(apiPath) {
  const response = await fetch(`${FOOTBALL_API_BASE}${apiPath}`, {
    headers: { "x-apisports-key": API_SPORTS_KEY, "Accept": "application/json" }
  });
  const body = await response.json().catch(() => ({}));
  if (!response.ok || (body.errors && Object.keys(body.errors).length)) {
    const detail = body.message || (body.errors ? JSON.stringify(body.errors) : `API-Sports returned HTTP ${response.status}`);
    const error = new Error(detail); error.status = response.status || 502; throw error;
  }
  return body;
}

function eventName(event) { return `${event.away_team} vs ${event.home_team}`; }
async function saveSnapshot(event, bookmaker, market, outcome) {
  const point = outcome.point == null ? null : Number(outcome.point), price = Number(outcome.price);
  if (!Number.isFinite(price)) return;
  if (pool) {
    await pool.query(`INSERT INTO odds_snapshots (event_id,sport_key,event_name,commence_time,bookmaker,market,outcome,point,price) VALUES ($1,$2,$3,$4,$5,$6,$7,$8,$9)`,
      [event.id,event.sport_key,eventName(event),event.commence_time,bookmaker.title,market.key,outcome.name,point,price]);
  } else {
    memorySnapshots.push({ event_id:event.id,sport_key:event.sport_key,event_name:eventName(event),commence_time:event.commence_time,bookmaker:bookmaker.title,market:market.key,outcome:outcome.name,point,price,captured_at:new Date().toISOString() });
    if (memorySnapshots.length > 12000) memorySnapshots = memorySnapshots.slice(-9000);
  }
}
async function getPrevious(event, bookmaker, market, outcome) {
  const point = outcome.point == null ? null : Number(outcome.point);
  if (pool) {
    const result = await pool.query(`SELECT price,captured_at FROM odds_snapshots WHERE event_id=$1 AND bookmaker=$2 AND market=$3 AND outcome=$4 AND point IS NOT DISTINCT FROM $5 ORDER BY captured_at DESC LIMIT 1`,
      [event.id,bookmaker.title,market.key,outcome.name,point]);
    return result.rows[0] || null;
  }
  return memorySnapshots.filter(s => s.event_id===event.id && s.bookmaker===bookmaker.title && s.market===market.key && s.outcome===outcome.name && s.point===point)
    .sort((a,b)=>new Date(b.captured_at)-new Date(a.captured_at))[0] || null;
}

function allowYouTubeRequest(req, res) {
  const now = Date.now();
  const ip = String(req.headers["x-forwarded-for"] || req.socket.remoteAddress || "unknown").split(",")[0].trim();
  let record = youtubeRequests.get(ip);
  if (!record || now - record.startedAt >= YOUTUBE_RATE_WINDOW_MS) {
    record = { startedAt: now, count: 0 };
  }
  record.count += 1;
  youtubeRequests.set(ip, record);
  if (record.count > YOUTUBE_RATE_LIMIT) {
    res.status(429).json({ error: "Too many video searches. Please wait a minute and try again." });
    return false;
  }
  if (youtubeRequests.size > 2000) {
    for (const [key, value] of youtubeRequests) {
      if (now - value.startedAt > YOUTUBE_RATE_WINDOW_MS) youtubeRequests.delete(key);
    }
  }
  return true;
}

// Health check: API keys are never returned, only configured/not-configured flags.
app.get("/api/health", (req,res) => res.json({
  ok:true,
  oddsProviderConfigured:Boolean(ODDS_API_KEY),
  apiSportsConfigured:Boolean(API_SPORTS_KEY),
  youtubeConfigured:Boolean(YOUTUBE_API_KEY),
  database:Boolean(pool)
}));

// Search YouTube for a match. Only videos marked embeddable by YouTube are returned.
// The API key stays on the server and is never sent to the browser.
app.get("/api/videos/search", async (req,res) => {
  if (!requireYouTubeKey(res)) return;
  if (!allowYouTubeRequest(req,res)) return;

  const query = String(req.query.q || "").trim().replace(/\s+/g, " ");
  if (query.length < 3) return res.status(400).json({ error: "Enter a match or team name to search." });
  if (query.length > 120) return res.status(400).json({ error: "Search text is too long (maximum 120 characters)." });

  const cacheKey = query.toLowerCase();
  const cached = youtubeCache.get(cacheKey);
  if (cached && Date.now() - cached.savedAt < YOUTUBE_CACHE_MS) {
    res.set("Cache-Control", "private, max-age=60");
    return res.json({ query, cached:true, items:cached.items });
  }

  try {
    const params = new URLSearchParams({
      part: "snippet",
      type: "video",
      q: `${query} match highlights`,
      maxResults: "10",
      order: "relevance",
      videoEmbeddable: "true",
      safeSearch: "moderate",
      key: YOUTUBE_API_KEY
    });
    const response = await fetch(`${YOUTUBE_API_BASE}/search?${params.toString()}`);
    const body = await response.json().catch(() => ({}));
    if (!response.ok || body.error) {
      const message = body.error?.message || `YouTube search returned HTTP ${response.status}`;
      const status = response.status === 403 ? 502 : (response.status || 502);
      return res.status(status).json({
        error: message,
        help: "Check that YouTube Data API v3 is enabled and the API key is valid, unrestricted for this server, and has quota available."
      });
    }

    const items = (body.items || [])
      .filter(item => item.id?.videoId)
      .map(item => {
        const videoId = item.id.videoId;
        const snippet = item.snippet || {};
        return {
          videoId,
          title: snippet.title || "YouTube video",
          channelTitle: snippet.channelTitle || "",
          description: snippet.description || "",
          publishedAt: snippet.publishedAt || null,
          thumbnail: snippet.thumbnails?.high?.url || snippet.thumbnails?.medium?.url || snippet.thumbnails?.default?.url || null,
          embedUrl: `https://www.youtube-nocookie.com/embed/${encodeURIComponent(videoId)}`,
          watchUrl: `https://www.youtube.com/watch?v=${encodeURIComponent(videoId)}`
        };
      });

    youtubeCache.set(cacheKey, { savedAt:Date.now(), items });
    if (youtubeCache.size > 150) {
      const firstKey = youtubeCache.keys().next().value;
      youtubeCache.delete(firstKey);
    }
    res.set("Cache-Control", "private, max-age=60");
    res.json({ query, cached:false, items });
  } catch (error) {
    res.status(502).json({ error: "Could not reach YouTube right now. Please try again.", detail:error.message });
  }
});

// Existing The Odds API endpoints — retained for the current odds dashboard.
app.get("/api/sports", async (req,res) => {
  if (!requireOddsKey(res)) return;
  try { const {body,headers}=await oddsFetch("/sports/?all=true"); res.set("X-Requests-Last",headers.get("x-requests-last")||""); res.set("X-Requests-Remaining",headers.get("x-requests-remaining")||""); res.json(body.filter(s=>s.active)); }
  catch(error){res.status(error.status||502).json({error:error.message});}
});
app.get("/api/odds", async (req,res) => {
  if (!requireOddsKey(res)) return;
  const sport=String(req.query.sport||""), regions=String(req.query.regions||"uk,eu,au,us"), markets=String(req.query.markets||"h2h");
  if(!/^[a-zA-Z0-9_]+$/.test(sport)) return res.status(400).json({error:"Choose a valid sport first."});
  const allowedRegions=new Set(["uk","eu","au","us"]), safeRegions=regions.split(",").filter(r=>allowedRegions.has(r)).join(",");
  const allowedMarkets=new Set(["h2h","spreads","totals"]), safeMarkets=markets.split(",").filter(m=>allowedMarkets.has(m)).join(",");
  if(!safeRegions||!safeMarkets) return res.status(400).json({error:"Invalid region or market."});
  try {
    const {body,headers}=await oddsFetch(`/sports/${encodeURIComponent(sport)}/odds/?regions=${safeRegions}&markets=${safeMarkets}&oddsFormat=decimal&dateFormat=iso`);
    const events=[];
    for(const event of body){const bookmakers=[];for(const book of (event.bookmakers||[])){const marketsOut=[];for(const market of (book.markets||[])){const outcomes=[];for(const outcome of (market.outcomes||[])){const previous=await getPrevious(event,book,market,outcome), currentPrice=Number(outcome.price), previousPrice=previous?Number(previous.price):null;outcomes.push({name:outcome.name,price:currentPrice,point:outcome.point??null,previousPrice,movement:previousPrice==null?"new":currentPrice>previousPrice?"up":currentPrice<previousPrice?"down":"same",previousCapturedAt:previous?.captured_at||null});await saveSnapshot(event,book,market,outcome);}marketsOut.push({key:market.key,outcomes});}bookmakers.push({key:book.key,title:book.title,lastUpdate:book.last_update,markets:marketsOut});}events.push({id:event.id,sportKey:event.sport_key,sportTitle:event.sport_title,commenceTime:event.commence_time,homeTeam:event.home_team,awayTeam:event.away_team,bookmakers});}
    res.set("X-Requests-Last",headers.get("x-requests-last")||"");res.set("X-Requests-Remaining",headers.get("x-requests-remaining")||"");
    res.json({events,quota:{used:headers.get("x-requests-last"),remaining:headers.get("x-requests-remaining")},movementNote:"Movement compares this refresh with the previous snapshot captured by this site."});
  } catch(error){res.status(error.status||502).json({error:error.message});}
});
app.get("/api/movement", async (req,res) => {
  const limit=Math.min(Number(req.query.limit)||100,300);
  try {let rows;if(pool){const result=await pool.query(`WITH ranked AS (SELECT *,LAG(price) OVER (PARTITION BY event_id,bookmaker,market,outcome,point ORDER BY captured_at) AS previous_price FROM odds_snapshots WHERE captured_at>NOW()-INTERVAL '7 days') SELECT * FROM ranked WHERE previous_price IS NOT NULL AND price<>previous_price ORDER BY captured_at DESC LIMIT $1`,[limit]);rows=result.rows;}else{rows=[];const grouped=new Map();for(const item of memorySnapshots){const key=[item.event_id,item.bookmaker,item.market,item.outcome,item.point].join("|");const old=grouped.get(key);if(old&&Number(old.price)!==Number(item.price))rows.push({...item,previous_price:old.price});grouped.set(key,item);}rows.sort((a,b)=>new Date(b.captured_at)-new Date(a.captured_at));rows=rows.slice(0,limit);}res.json({movements:rows});}
  catch(error){res.status(500).json({error:"Could not load movement history."});}
});

// API-Sports / API-Football endpoints for the Live Sports TV dashboard.
app.get("/api/live/football", async (req,res) => {
  if(!requireSportsKey(res)) return;
  try {const data=await sportsFetch("/fixtures?live=all");res.set("Cache-Control","no-store");res.json(data);}
  catch(error){res.status(error.status||502).json({error:error.message});}
});
app.get("/api/live/football/:fixtureId", async (req,res) => {
  if(!requireSportsKey(res)) return;
  const fixtureId=String(req.params.fixtureId||"");if(!/^\d+$/.test(fixtureId))return res.status(400).json({error:"Invalid fixture ID."});
  try {
    const [fixtureData,eventData,statsData]=await Promise.all([
      sportsFetch(`/fixtures?id=${fixtureId}`),
      sportsFetch(`/fixtures/events?fixture=${fixtureId}`),
      sportsFetch(`/fixtures/statistics?fixture=${fixtureId}`)
    ]);
    const fixture=fixtureData.response?.[0]||{};
    res.set("Cache-Control","no-store");
    res.json({...fixture,events:eventData.response||[],statistics:statsData.response||[]});
  } catch(error){res.status(error.status||502).json({error:error.message});}
});

app.get("*", (req,res) => res.sendFile(path.join(__dirname,"public","index.html")));
initDb().then(()=>app.listen(PORT,()=>console.log(`Bet Odds Draft running on port ${PORT}`))).catch(error=>{console.error("Database initialization failed:",error);process.exit(1);});
