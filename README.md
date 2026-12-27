  "description": "Patient appointment and diagnostic booking demo with admin scheduling",
  "scripts": {
    "start": "node server.js",
    "test": "node --test"
  },
  "engines": {
    "node": ">=24"
  },
  "dependencies": {
    "@supabase/supabase-js": "^2.121.0",
    "dotenv": "^18.0.10"
  }
}
PS C:\Users\Shraddha Narvekar\Documents\GitHub\Hospital_Management_System> Get-Content server.js
'use strict';
const http = require('node:http');
const {DatabaseSync} = require('node:sqlite');
const {randomBytes, scryptSync, timingSafeEqual, createHash} = require('node:crypto');
const fs = require('node:fs');
const path = require('node:path');
const specialists = ['Pediatrics','Gynecology','Cardiology','Dermatology','Orthopedics'];
function hashPassword(password, salt=randomBytes(16).toString('hex')) {
  return salt+':'+scryptSync(password,salt,64).toString('hex');
}
function verifyPassword(password, stored) {
  const [salt, digest] = stored.split(':');
  return timingSafeEqual(Buffer.from(digest,'hex'),Buffer.from(hashPassword(password,salt).split(':')[1],'hex'));
}
const digest = value => createHash('sha256').update(value).digest('hex');
function localDate(date = new Date()) {
  return [date.getFullYear(),String(date.getMonth()+1).padStart(2,'0'),String(date.getDate()).padStart(2,'0')].join('-');
}
function future(date,time) { return new Date(date+'T'+time+':00').getTime() > Date.now(); }
function validDate(value) {
  if(typeof value !== 'string'|| !/^\d{4}-\d{2}-\d{2}$/.test(value)) return false;
  const d=new Date(value+'T12:00:00'); return !isNaN(d)&&localDate(d)===value;
}
function validTime(value) {return typeof value==='string' && /^(?:[01]\d|2[0-3]):(?:00|30)$/.test(value);}
function nextDate(days){const d=new Date();d.setDate(d.getDate()+days);return localDate(d)}
function validEmail(value){return typeof value==='string'&&value.length<=254&&/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);}
function clean(value,max=100){return typeof value==='string'?value.trim().slice(0,max):'';}
function error(status,message){throw Object.assign(new Error(message),{status});}
function initialize(db,seed) {
  db.exec(`
  PRAGMA foreign_keys=ON;
  PRAGMA busy_timeout=5000;
  PRAGMA journal_mode=WAL;
  CREATE TABLE IF NOT EXISTS users(id INTEGER PRIMARY KEY, name TEXT NOT NULL, email TEXT NOT NULL UNIQUE, password TEXT NOT NULL, role TEXT NOT NULL CHECK(role IN ('patient','admin')));
  CREATE TABLE IF NOT EXISTS resources(id INTEGER PRIMARY KEY, type TEXT NOT NULL CHECK(type IN ('doctor','test')), name TEXT NOT NULL, specialty TEXT NOT NULL, description TEXT NOT NULL, fee INTEGER NOT NULL CHECK(fee>=0));
  CREATE TABLE IF NOT EXISTS slots(id INTEGER PRIMARY KEY, resource_id INTEGER NOT NULL REFERENCES resources(id), date TEXT NOT NULL, time TEXT NOT NULL, UNIQUE(resource_id,date,time));
  CREATE TABLE IF NOT EXISTS bookings(id INTEGER PRIMARY KEY, user_id INTEGER NOT NULL REFERENCES users(id), slot_id INTEGER NOT NULL REFERENCES slots(id), amount INTEGER NOT NULL, reference TEXT NOT NULL UNIQUE, status TEXT NOT NULL CHECK(status IN ('confirmed','cancelled')), created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP);
  CREATE UNIQUE INDEX IF NOT EXISTS one_active_booking_per_slot ON bookings(slot_id) WHERE status='confirmed';
  CREATE TABLE IF NOT EXISTS sessions(token TEXT PRIMARY KEY, user_id INTEGER NOT NULL REFERENCES users(id), expires INTEGER NOT NULL);
  `);
  if(!db.prepare('SELECT 1 FROM users WHERE role=?').get('admin')){
    if(!seed && (!process.env.ADMIN_EMAIL || !process.env.ADMIN_PASSWORD || process.env.ADMIN_PASSWORD.length<12)) throw new Error('Set ADMIN_EMAIL and an ADMIN_PASSWORD of at least 12 characters when SEED_DEMO=false.');
    db.prepare('INSERT INTO users(name,email,password,role) VALUES(?,?,?,?)').run('Clinic Admin',(process.env.ADMIN_EMAIL||'admin@carewell.demo').toLowerCase(),hashPassword(process.env.ADMIN_PASSWORD||'AdminDemo123!'),'admin');
  }
  if(seed&&!db.prepare('SELECT 1 FROM resources LIMIT 1').get()){
    db.exec('BEGIN');
    try{
      const add=db.prepare('INSERT INTO resources(type,name,specialty,description,fee) VALUES(?,?,?,?,?)');
      const doctorData=[['Dr. Maya Patel','Pediatrics','Infant, child and adolescent care',600],['Dr. Ananya Rao','Gynecology','Womenâ€™s health consultations',800],['Dr. Arjun Mehta','Cardiology','Heart health consultations',1000],['Dr. Neha Shah','Dermatology','Skin, hair and nail care',700],['Dr. Vikram Iyer','Orthopedics','Bone, joint and mobility care',900]];
      const slot=db.prepare('INSERT INTO slots(resource_id,date,time) VALUES(?,?,?)');
      for(const row of doctorData){
        let id=add.run('doctor',...row).lastInsertRowid;
        for(let d=1;d<=7;d++)for(const t of ['09:00','09:30','10:00','11:00','14:00','15:30'])slot.run(id,nextDate(d),t);
      }
      for(const row of [['Complete blood count','Lab tests','Routine blood cell analysis',350],['Lipid profile','Lab tests','Cholesterol and triglyceride screening',600],['ECG','Diagnostic tests','Electrical activity of the heart',500],['Chest X-ray','Imaging','Chest imaging appointment',800]]){
        let id=add.run('test',...row).lastInsertRowid;
        for(let d=1;d<=7;d++)for(const t of ['08:00','08:30','09:00','11:30','13:00'])slot.run(id,nextDate(d),t);
      }
      db.prepare('INSERT OR IGNORE INTO users(name,email,password,role) VALUES(?,?,?,?)').run('Demo Patient','patient@carewell.demo',hashPassword('PatientDemo123!'),'patient');
      db.exec('COMMIT');
    }catch(e){db.exec('ROLLBACK');throw e;}
  }
}
function createApp({dbPath=process.env.DB_PATH||path.join(__dirname,'data','carewell.sqlite'),seed=process.env.SEED_DEMO!=='false'}={}){
  if(dbPath!==':memory:')fs.mkdirSync(path.dirname(dbPath),{recursive:true});
  const db=new DatabaseSync(dbPath);initialize(db,seed);
  const attempts = new Map();
  function user(req){
    const token=(req.headers.cookie||'').split(';').map(x=>x.trim()).find(x=>x.startsWith('carewell_session='))?.split('=')[1];
    if(!token)return null;
    return db.prepare('SELECT u.id,u.name,u.email,u.role FROM sessions s JOIN users u ON u.id=s.user_id WHERE s.token=? AND s.expires>?').get(digest(token),Date.now())||null;
  }
  function auth(req,role){const u=user(req);if(!u)error(401,'Please sign in first.');if(role&&u.role!==role)error(403,'You do not have access to this action.');return u;}
  function session(res,id){
    const token=randomBytes(32).toString('hex');
    db.prepare('DELETE FROM sessions WHERE expires<=?').run(Date.now());
    db.prepare('INSERT INTO sessions VALUES(?,?,?)').run(digest(token),id,Date.now()+86400000);
    res.setHeader('Set-Cookie','carewell_session='+token+'; HttpOnly; SameSite=Strict; Path=/; Max-Age=86400'+(process.env.SECURE_COOKIES==='true'?'; Secure':''));
  }
  const json=(res,status,data)=>{res.writeHead(status,{'Content-Type':'application/json; charset=utf-8','Cache-Control':'no-store'});res.end(JSON.stringify(data));};
  async function body(req){
    let raw='';for await(const chunk of req){raw+=chunk;if(raw.length>16000)error(413,'Request too large.');}
    try{let obj=JSON.parse(raw||'{}');if(!obj||typeof obj!=='object'||Array.isArray(obj))throw Error();return obj;}catch{error(400,'Invalid JSON request.');}
  }
  function resource(id){return db.prepare('SELECT * FROM resources WHERE id=?').get(id);}
  function slot(id){return db.prepare('SELECT s.*,r.name,r.type,r.fee FROM slots s JOIN resources r ON r.id=s.resource_id WHERE s.id=?').get(id);}
  const bookingQuery=`SELECT b.id,b.status,b.amount,b.reference,b.created_at,s.date,s.time,r.name,r.type,r.specialty,u.name AS patient,u.email AS patient_email FROM bookings b JOIN slots s ON s.id=b.slot_id JOIN resources r ON r.id=s.resource_id JOIN users u ON u.id=b.user_id`;
  async function handle(req,res){
    res.setHeader('X-Content-Type-Options','nosniff');res.setHeader('X-Frame-Options','DENY');res.setHeader('Referrer-Policy','no-referrer');
    res.setHeader('Content-Security-Policy',"default-src 'self'; style-src 'self'; script-src 'self'; img-src 'self' data:; frame-ancestors 'none'; base-uri 'none'; form-action 'self'");
    const url=new URL(req.url,'http://localhost');const p=url.pathname;const method=req.method;
    if(!p.startsWith('/api/')){
      const files={'/':'index.html','/index.html':'index.html','/app.js':'app.js','/styles.css':'styles.css'};
      if(method!=='GET'||!files[p])return json(res,404,{error:'Page not found.'});
      const ext=path.extname(files[p]);res.writeHead(200,{'Content-Type':{'.html':'text/html; charset=utf-8','.js':'text/javascript; charset=utf-8','.css':'text/css; charset=utf-8'}[ext]});return res.end(fs.readFileSync(path.join(__dirname,'public',files[p])));
    }
    if(!['GET','HEAD'].includes(method)){
      if(req.headers['sec-fetch-site']==='cross-site')error(403,'Cross-site request blocked.');
      if(req.headers.origin&&new URL(req.headers.origin).host!==req.headers.host)error(403,'Origin not allowed.');
      if(!(req.headers['content-type']||'').startsWith('application/json'))error(415,'JSON is required.');
    }
    if(method==='GET'&&p==='/api/me')return json(res,200,{user:user(req),specialties:specialists,demo:seed});
    if(method==='POST'&&(p==='/api/register'||p==='/api/login')){
      const key=req.socket.remoteAddress;const now=Date.now(); let a=attempts.get(key);
      if(!a||now-a.start>60000){a={start:now,count:0};attempts.set(key,a);}
      if(++a.count>30)error(429,'Too many attempts. Try again shortly.');
      const b=await body(req);const email=clean(b.email,254).toLowerCase();const pw=b.password;
      if(!validEmail(email)||typeof pw!=='string'||pw.length<8||pw.length>128)error(400,'Enter a valid email and password (8â€“128 characters).');
      let id;
      if(p.endsWith('register')){
        const name=clean(b.name);if(!name)error(400,'Enter your full name.');
        if(db.prepare('SELECT 1 FROM users WHERE email=?').get(email))error(409,'This email is already registered.');
        id=db.prepare('INSERT INTO users(name,email,password,role) VALUES(?,?,?,?)').run(name,email,hashPassword(pw),'patient').lastInsertRowid;
      }else{
        const u=db.prepare('SELECT * FROM users WHERE email=?').get(email);
        if(!u||!verifyPassword(pw,u.password)|| (b.role&&b.role!==u.role))error(401,'Email or password is incorrect for this portal.');
        id=u.id;
      }
      session(res,id);return json(res,200,{user:db.prepare('SELECT id,name,email,role FROM users WHERE id=?').get(id)});
    }
    if(method==='POST'&&p==='/api/logout'){
      const token=(req.headers.cookie||'').split(';').map(x=>x.trim()).find(x=>x.startsWith('carewell_session='))?.split('=')[1];
      if(token)db.prepare('DELETE FROM sessions WHERE token=?').run(digest(token));
      res.setHeader('Set-Cookie','carewell_session=; HttpOnly; SameSite=Strict; Path=/; Max-Age=0');return json(res,200,{ok:true});
    }
    if(method==='GET'&&p==='/api/resources'){auth(req);return json(res,200,{resources:db.prepare('SELECT * FROM resources ORDER BY type,id').all()});}
    if(method==='GET'&&/^\/api\/resources\/\d+\/slots$/.test(p)){
      const u=auth(req);const id=Number(p.split('/')[3]);if(!resource(id))error(404,'Service not found.');
      const slots=db.prepare(`SELECT s.id,s.date,s.time,CASE WHEN b.id IS NULL THEN 0 ELSE 1 END AS booked FROM slots s LEFT JOIN bookings b ON b.slot_id=s.id AND b.status='confirmed' WHERE s.resource_id=? ORDER BY s.date,s.time`).all(id).filter(s=>future(s.date,s.time));
      return json(res,200,{slots});
    }
    if(method==='GET'&&p==='/api/bookings'){
      const u=auth(req);const rows=u.role==='admin'?db.prepare(bookingQuery+' ORDER BY s.date DESC,s.time DESC').all():db.prepare(bookingQuery+' WHERE b.user_id=? ORDER BY s.date DESC,s.time DESC').all(u.id);return json(res,200,{bookings:rows});
    }
    if(method==='POST'&&p==='/api/bookings'){
      const u=auth(req,'patient');const b=await body(req);if(!Number.isSafeInteger(b.slotId)||b.payment!=='demo_success')error(400,'Choose an appointment and confirm simulated payment.');
      db.exec('BEGIN IMMEDIATE');
      try{
        const s=slot(b.slotId);if(!s||!future(s.date,s.time))error(400,'This appointment is no longer available.');
        if(db.prepare("SELECT 1 FROM bookings WHERE slot_id=? AND status='confirmed'").get(s.id))error(409,'Someone already booked this slot. Choose another time.');
        const reference='CW-'+randomBytes(5).toString('hex').toUpperCase();
        const result=db.prepare("INSERT INTO bookings(user_id,slot_id,amount,reference,status) VALUES(?,?,?,?,'confirmed')").run(u.id,s.id,s.fee,reference);
        db.exec('COMMIT');return json(res,201,{booking:db.prepare(bookingQuery+' WHERE b.id=?').get(result.lastInsertRowid)});
      }catch(e){db.exec('ROLLBACK');throw e;}
    }
    if(method==='POST'&&/^\/api\/bookings\/\d+\/cancel$/.test(p)){
      const u=auth(req);const id=Number(p.split('/')[3]);const b=db.prepare('SELECT b.*,s.date,s.time FROM bookings b JOIN slots s ON s.id=b.slot_id WHERE b.id=?').get(id);
      if(!b||(u.role!=='admin'&&b.user_id!==u.id))error(404,'Booking not found.');
      if(b.status!=='confirmed'||!future(b.date,b.time))error(400,'Only upcoming confirmed appointments can be cancelled.');
      db.prepare("UPDATE bookings SET status='cancelled' WHERE id=?").run(id);return json(res,200,{ok:true});
    }
    if(method==='POST'&&p==='/api/admin/resources'){
      auth(req,'admin');const b=await body(req);const name=clean(b.name),specialty=clean(b.specialty),description=clean(b.description,300),fee=b.fee;
      if(!['doctor','test'].includes(b.type)||!name||!specialty||!description||!Number.isSafeInteger(fee)||fee<0||fee>100000||(b.type==='doctor'&&!specialists.includes(specialty)))error(400,'Enter a valid service name, specialty, description and fee.');
      const id=db.prepare('INSERT INTO resources(type,name,specialty,description,fee) VALUES(?,?,?,?,?)').run(b.type,name,specialty,description,fee).lastInsertRowid;
      return json(res,201,{resource:resource(id)});
    }
    if(method==='POST'&&p==='/api/admin/slots'){
      auth(req,'admin');const b=await body(req);
      if(!Number.isSafeInteger(b.resourceId)||!resource(b.resourceId)||!validDate(b.date)||!validTime(b.start)||!validTime(b.end)||b.start>=b.end||!future(b.date,b.start))error(400,'Choose a future date and a valid half-hour start and end time.');
      const minutes=t=>Number(t.slice(0,2))*60+Number(t.slice(3));const fmt=n=>String(Math.floor(n/60)).padStart(2,'0')+':'+String(n%60).padStart(2,'0');
      let count=0;db.exec('BEGIN IMMEDIATE');
      try{const add=db.prepare('INSERT OR IGNORE INTO slots(resource_id,date,time) VALUES(?,?,?)');for(let t=minutes(b.start);t<minutes(b.end);t+=30)count+=Number(add.run(b.resourceId,b.date,fmt(t)).changes);db.exec('COMMIT');}
      catch(e){db.exec('ROLLBACK');throw e;}
      return json(res,201,{added:count});
    }
    if(method==='DELETE'&&/^\/api\/admin\/slots\/\d+$/.test(p)){
      auth(req,'admin');let id=Number(p.split('/')[4]);if(db.prepare('SELECT 1 FROM bookings WHERE slot_id=?').get(id))error(409,'Slots with booking history cannot be deleted.');
      if(!db.prepare('DELETE FROM slots WHERE id=?').run(id).changes)error(404,'Slot not found.');
      return json(res,200,{ok:true});
    }
    error(404,'Endpoint not found.');
  }
  const server=http.createServer((req,res)=>{handle(req,res).catch(e=>{if(!e.status)console.error(e);if(!res.headersSent)json(res,e.status||500,{error:e.status?e.message:'Something went wrong.'});else res.end();});});
  server.on('close',()=>db.close());return server;
}
if(require.main===module){
  const port=Number(process.env.PORT||3000);const host=process.env.HOST||'127.0.0.1';
  createApp().listen(port,host,()=>console.log('Carewell running at http://'+host+':'+port));
}
module.exports={createApp};
PS C:\Users\Shraddha Narvekar\Documents\GitHub\Hospital_Management_System> Get-ChildItem public -Recurse -Name
app.js
index.html
styles.css
PS C:\Users\Shraddha Narvekar\Documents\GitHub\Hospital_Management_System> 
