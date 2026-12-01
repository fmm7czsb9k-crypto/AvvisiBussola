# AvvisiBussola
const loadPublicLong=(()=>{
const VERSION = 'V4 · 18 ottobre 2026';
function candles(rows, now, step) {
  if (!Array.isArray(rows) || rows.length < 60) throw new Error('Storico insufficiente');
  const parsed = rows.map(r => ({t:+r[0],o:+r[1],h:+r[2],l:+r[3],c:+r[4],v:+r[5],end:+r[6]}));
  parsed.forEach((r,i) => {
    if (![r.t,r.o,r.h,r.l,r.c,r.v,r.end].every(Number.isFinite) || r.t%step!==0 || r.t>now || r.l<=0 || r.h<Math.max(r.o,r.c) || r.l>Math.min(r.o,r.c) || r.v<0 || r.end-r.t!==step-1 || (i && r.t-parsed[i-1].t!==step)) throw new Error('Candele incomplete o non coerenti');
  });
  const closed=parsed.filter(r=>r.end<now);
  if (!closed.length || now-closed.at(-1).end>step+15000) throw new Error('Candele non aggiornate');
  return {all:parsed,closed};
}
function ema(series,n=20) {
  let sum=0,value; return series.map((r,i)=>{sum+=r.c;if(i===n-1)value=sum/n;else if(i>=n)value+=(r.c-value)*2/(n+1);return value??null;});
}
function atr(series,n=14) {
  let sum=0,value;return series.map((r,i)=>{const tr=i?Math.max(r.h-r.l,Math.abs(r.h-series[i-1].c),Math.abs(r.l-series[i-1].c)):r.h-r.l;sum+=tr;if(i===n-1)value=sum/n;else if(i>=n)value=(value*(n-1)+tr)/n;return value??null;});
}
function regime(series) {
  const es=ema(series),value=es.at(-1),prior=es.at(-2),c=series.at(-1).c;
  return {value,prior,c,state:c<value&&value<prior?'ribassista':c>value&&value>prior?'rialzista':'misto'};
}
function costs(entry,stop,target,feePct=.0775,slipPct=.01) {
  const f=feePct/100,s=slipPct/100;
  const buy=entry*(1+s)*(1+f),sellStop=stop*(1-s)*(1-f),sellTarget=target*(1-s)*(1-f);
  const loss=buy-sellStop,reward=sellTarget-buy,cost=buy-entry+target-sellTarget;
  return {buy,loss,reward,cost,ratio:target>entry?cost/(target-entry):Infinity,rr:loss>0?reward/loss:0};
}
function analyze(raw,fee=.0775,slip=.01) {
  const now=+raw.time.serverTime;
  if (!Number.isFinite(now) || ![+raw.ticker.lastPrice,+raw.ticker.closeTime,+raw.ticker.bidPrice,+raw.ticker.askPrice].every(Number.isFinite) || +raw.ticker.lastPrice<=0 || +raw.ticker.bidPrice<=0 || +raw.ticker.askPrice<+raw.ticker.bidPrice || now-raw.ticker.closeTime>60000 || raw.ticker.closeTime>now+5000) throw new Error('Quotazione non verificabile');
  const series={m15:candles(raw.m15,now,900000),h1:candles(raw.h1,now,3600000),h4:candles(raw.h4,now,14400000),m1:raw.m1?candles(raw.m1,now,60000):null};
  const day=Math.floor(now/86400000)*86400000,previous=series.m15.closed.filter(r=>r.t>=day-86400000&&r.t<day);
  if (previous.length!==96) throw new Error('Manca il giorno UTC precedente completo');
  const support=Math.min(...previous.map(r=>r.l)),high=Math.max(...previous.map(r=>r.h)),target=(support+high)/2;
  const a=series.m15.closed,atrs=atr(a),h1=regime(series.h1.closed),h4=regime(series.h4.closed);
  const trendPass=!(h1.state==='ribassista'&&h4.state==='ribassista');
  const last=a.at(-1),sweep=a.at(-2);
  const recovered=sweep.t>=day&&sweep.l<support&&sweep.c>support;
  const confirmed=recovered&&last.c>support&&last.l>=sweep.l;
  const pending=last.t>=day&&last.l<support&&last.c>support;
  const available=last.end+1+60000;
  const entry=confirmed?series.m1?.all.find(r=>r.t===available)?.o??null:null;
  const stop=confirmed?sweep.l-.1*atrs.at(-1):null,maxEntry=confirmed?last.c+.25*atrs.at(-1):null;
  const timely=confirmed&&now>=available&&now<available+60000;
  const validGeometry=confirmed&&Number.isFinite(entry)&&entry>stop&&entry<target&&entry*(1+slip/100)<=maxEntry;
  const estimate=validGeometry?costs(entry,stop,target,fee,slip):null;
  const costPass=!!estimate&&estimate.reward>0&&estimate.ratio<=.25;
  const candidate=confirmed&&trendPass&&validGeometry&&costPass&&timely;
  const bestCase=costs(support,support-1,target,fee,slip);
  const reason=candidate?'Conferma tecnica presente. Verifica eventi e quotazioni Bybit EU.':
    !trendPass?'1h e 4h ribassiste: il protocollo esclude nuovi ingressi.':
    bestCase.ratio>.25?'Il target lascia troppo poco margine dopo i costi ipotizzati.':
    pending?'Recupero in corso: manca la seconda candela 15m chiusa.':
    !confirmed?'Manca un recupero confermato del minimo di ieri.':
    !timely?(now<available?'Conferma tecnica presente: attendere il minuto di ingresso.':'Conferma scaduta: non inseguire il prezzo.'):
    entry===null?'Apertura del minuto di ingresso non disponibile.':
    !validGeometry?'Il prezzo attuale non rispetta ingresso, stop e target.':'Il costo supera il 25% del movimento previsto.';
  return {now,series,support,high,target,atr:atrs.at(-1),h1,h4,trendPass,recovered,confirmed,pending,candidate,reason,entry,stop,maxEntry,estimate,costPass,bestCase,timely,validGeometry,last,available,expires:Math.min(available+4*3600000,day+86400000)};
}
function sizePlan({capital,risk,entry,stop,target,fee,slip},remaining=Infinity) {
  if (![capital,risk,entry,stop,target,fee,slip].every(Number.isFinite)||capital<=0||risk<=0||risk>.25||entry<=0||stop<=0||stop>=entry||target<=entry||fee<0||fee>2||slip<0||slip>5) throw new Error('Inserisci capitale positivo, rischio fino a 0,25% e livelli SL < ingresso < TP.');
  const c=costs(entry,stop,target,fee,slip),budget=Math.min(capital*risk/100,remaining);
  if (budget<=0) throw new Error('Limite di perdita giornaliera raggiunto.');
  if(c.reward<=0) throw new Error('Il target non copre i costi stimati.');
  const q=Math.floor(Math.min(budget/c.loss,capital/c.buy)*1e8)/1e8;
  if(q<=0)throw new Error('Quantità troppo piccola.');
  if(![q,budget,q*entry,q*c.loss,q*c.reward,q*c.buy].every(Number.isFinite))throw new Error('Importi fuori dall’intervallo calcolabile.');
  return {...c,q,budget,notional:q*entry,lossNet:q*c.loss,rewardNet:q*c.reward,cash:q*c.buy};
}
function closingPnl(trade,exit) {
  if(!Number.isFinite(exit)||exit<=0)throw new Error('Prezzo di uscita non valido');
  return trade.q*(exit*(1-trade.slip/100)*(1-trade.fee/100)-trade.entry*(1+trade.slip/100)*(1+trade.fee/100));
}
function dailyBudget(journal,capital,now=Date.now()) {
  const day=Math.floor(now/86400000)*86400000;
  const today=journal.filter(t=>t.closedAt>=day&&t.closedAt<day+86400000);
  const pnl=today.reduce((s,t)=>s+t.pnl,0),stops=today.filter(t=>t.reason==='stop').length;
  const closedCapital=today.map(t=>t.capital).filter(x=>Number.isFinite(x)&&x>0);
  const base=Math.min(capital,...closedCapital);
  return {pnl,stops,base,limit:base*.005,remaining:stops>=2?0:Math.max(0,base*.005+Math.min(0,pnl))};
}

function fiveMinuteSeries(rows,now){
 if(!Array.isArray(rows)||!rows.length||!Number.isFinite(now))throw Error('Minuti mancanti');
 const groups=new Map();rows.forEach((b,i)=>{if(b.t%60000||b.end!==b.t+59999||b.t>now||!['o','h','l','c','v'].every(k=>Number.isFinite(b[k]))||b.l<=0||b.v<0||b.h<Math.max(b.o,b.c)||b.l>Math.min(b.o,b.c)||(i&&b.t!==rows[i-1].t+60000))throw Error('Minuti non coerenti');const t=Math.floor(b.t/300000)*300000,g=groups.get(t);if(g){g.h=Math.max(g.h,b.h);g.l=Math.min(g.l,b.l);g.c=b.c;g.v+=b.v;g.samples++;}else groups.set(t,{t,end:t+299999,o:b.o,h:b.h,l:b.l,c:b.c,v:b.v,samples:1,first:b.t});});
 const all=[...groups.values()].filter(b=>b.first===b.t&&(b.end>=now||b.samples===5)).map(({samples,first,...b})=>b);
 return {all,closed:all.filter(b=>b.end<now)};
}
function shortSnapshot(analysis){
 const rows=analysis.series.m1?.closed;if(!rows||rows.length<16)throw Error('Storico breve insufficiente');
 const last=rows.at(-1),changes=[1,5,15].map(minutes=>({minutes,pct:(last.c/rows.at(-1-minutes).c-1)*100}));
 const five=analysis.series.m5.closed,es=ema(five,9),value=es.at(-1),previous=es.at(-2),close=five.at(-1)?.c;
 const trend=Number.isFinite(value)&&Number.isFinite(previous)?close>value&&value>previous?'rialzista':close<value&&value<previous?'ribassista':'mista':'non disponibile';
 const reference=analysis.series.m15.closed.at(-1),position=last.c>reference.h?'Sopra il massimo 15m':last.c<reference.l?'Sotto il minimo 15m':'Dentro il range 15m';
 return {changes,trend,position,low:reference.l,high:reference.h,rangePct:(reference.h-reference.l)/reference.o*100,referenceTime:reference.t,referenceEnd:reference.end+1,end:last.end+1,close:last.c};
}
function breakEvenPrice(entry,feePct,slipPct){
 if(![entry,feePct,slipPct].every(Number.isFinite)||entry<=0||feePct<0||feePct>=100||slipPct<0||slipPct>=100)throw Error('Costi da verificare');
 const f=feePct/100,s=slipPct/100,price=entry*(1+s)*(1+f)/((1-s)*(1-f));
 return {price,pct:(price/entry-1)*100};
}


function parseAmount(value) {
  if(typeof value==='number')return Number.isFinite(value)?value:NaN;
  let s=String(value??'').trim().replace(/[\s\u00a0\u202f]/g,'');
  if(s.includes(',')&&s.includes('.')){
    if(!/^-?\d{1,3}(?:\.\d{3})+,\d+$/.test(s))return NaN;
    s=s.replaceAll('.','').replace(',','.');
  }else if(s.includes(','))s=s.replace(',','.');
  const n=Number(s);return /^-?(?:\d+(?:\.\d+)?|\.\d+)$/.test(s)&&Number.isFinite(n)?n:NaN;
}
function snapshotFresh(raw,elapsed,failed=false) {
  if(!raw||failed||!Number.isFinite(elapsed)||elapsed<0||elapsed>=60000)return false;
  const now=+raw.time?.serverTime,quote=+raw.ticker?.closeTime,age=now-quote+elapsed;
  return Number.isFinite(age)&&age>=-5000&&age<60000&&Math.floor(now/900000)===Math.floor((now+elapsed)/900000);
}
function duration(ms) {
  const seconds=Math.max(0,Math.ceil(ms/1000)),h=Math.floor(seconds/3600),m=Math.floor(seconds%3600/60),s=seconds%60;
  return h?`${h}h ${String(m).padStart(2,'0')}m`:`${String(m).padStart(2,'0')}:${String(s).padStart(2,'0')}`;
}
function decision(a,now,{fresh=false,open=null,locked=false}={}) {
  if(open)return {kind:'open',title:'Segui la simulazione',action:'Apri la posizione',reason:now>=open.expires?'Tempo scaduto. Registra il prezzo di uscita.':!fresh?'Prezzo non aggiornato. I livelli registrati restano visibili.':'Controlla i livelli e il tempo residuo nel Piano.',next:'Scadenza simulazione',deadline:open.expires};
  if(!fresh||!a)return {kind:'missing',title:'Dati insufficienti',action:'Riprova ora',reason:'Aggiorna prezzi e candele prima di valutare un segnale.',next:'Analisi in attesa',deadline:null};
  if(locked)return {kind:'wait',title:'Stop per oggi',action:'Vedi il Piano',reason:'Raggiunto il limite giornaliero del laboratorio. Nessun nuovo ingresso.',next:'Nuovo giorno UTC',deadline:(Math.floor(now/86400000)+1)*86400000};
  const next=(Math.floor(now/900000)+1)*900000;
  if(a.confirmed&&a.trendPass&&a.validGeometry&&a.costPass&&now>=a.available+60000)return {kind:'expired',title:'Segnale scaduto',action:'Vedi le condizioni',reason:'La finestra è terminata. Non inseguire il prezzo.',next:'Prossima candela 15m',deadline:next};
  if(!a.trendPass)return {kind:'wait',title:'Attendere',action:'Vedi le condizioni',reason:'1h e 4h sono ribassiste: il protocollo esclude nuovi ingressi.',next:'Prossima candela 15m',deadline:next};
  if(a.confirmed&&now>=a.available&&a.entry===null)return {kind:'missing',title:'Dati insufficienti',action:'Riprova ora',reason:'Manca l’apertura del minuto di ingresso. Nessun prezzo sostitutivo.',next:'Fine finestra',deadline:a.available+60000};
  if(a.candidate&&now>=a.available&&now<a.available+60000)return {kind:'ready',title:'Scenario da testare',action:'Prepara il piano',reason:'Conferma tecnica presente. Macro e quotazione Bybit EU restano da verificare.',next:'Finestra termina tra',deadline:a.available+60000};
  if(a.confirmed&&now<a.available)return {kind:'wait',title:'Conferma presente',action:'Vedi le condizioni',reason:'Attendi l’apertura del minuto previsto; prezzi e costi verranno ricontrollati.',next:'Minuto di ingresso tra',deadline:a.available};
  const reason=a.confirmed?a.reason:a.pending?'Primo recupero presente. Serve una seconda candela 15m chiusa senza un nuovo minimo.':'Manca il recupero confermato del minimo del giorno UTC precedente.';
  return {kind:'wait',title:'Attendere',action:'Vedi le condizioni',reason,next:'Prossima candela 15m',deadline:next};
}
const closeEnough=(a,b)=>Number.isFinite(a)&&Number.isFinite(b)&&Math.abs(a-b)<=Math.max(1e-7,Math.abs(b)*1e-9);
const BASE=['id','source','capital','risk','entry','stop','target','q','fee','slip','openedAt','expires','lossNet','rewardNet'];
function validTrade(t) {
  if(!t||typeof t.id!=='string'||!t.id||t.id.length>100||!['Manuale','A25 tecnico','Breve 5m'].includes(t.source))return false;
  if(!BASE.filter(k=>!['id','source'].includes(k)).every(k=>Number.isFinite(t[k])))return false;
  if(t.q<=0||t.capital<=0||t.risk<=0||t.risk>.25||t.stop<=0||t.stop>=t.entry||t.target<=t.entry||t.fee<0||t.fee>2||t.slip<0||t.slip>5||t.openedAt<=0||t.expires<=t.openedAt)return false;
  if(t.source==='Breve 5m'){if(!Number.isFinite(t.confirmedAt)||t.confirmedAt%300000!==0||t.openedAt<t.confirmedAt||t.openedAt>=t.confirmedAt+120000||t.expires!==t.confirmedAt+3600000)return false;}
  else if(t.expires!==Math.min(t.openedAt+14400000,(Math.floor(t.openedAt/86400000)+1)*86400000))return false;
  const c=costs(t.entry,t.stop,t.target,t.fee,t.slip);
  if(!closeEnough(t.lossNet,t.q*c.loss)||!closeEnough(t.rewardNet,t.q*c.reward)||t.lossNet>t.capital*t.risk/100+1e-6||t.q*c.buy>t.capital+1e-6)return false;
  return t.closedAt===null?t.pnl===null:Number.isFinite(t.closedAt)&&t.closedAt>=t.openedAt&&Number.isFinite(t.exit)&&t.exit>0&&['manuale','target','stop','tempo'].includes(t.reason)&&closeEnough(t.pnl,closingPnl(t,t.exit));
}
function validateJournal(journal) {
  if(!Array.isArray(journal)||journal.length>5000||!journal.every(validTrade))throw new Error('Il backup contiene operazioni non valide.');
  if(new Set(journal.map(t=>t.id)).size!==journal.length)throw new Error('Il backup contiene operazioni duplicate.');
  const ordered=[...journal].sort((a,b)=>a.openedAt-b.openedAt);
  for(let i=1;i<ordered.length;i++)if(ordered[i-1].closedAt===null||ordered[i].openedAt<ordered[i-1].closedAt)throw new Error('Il backup contiene posizioni sovrapposte.');
  return journal.map(t=>Object.fromEntries([...BASE,'confirmedAt','closedAt','pnl','exit','reason'].filter(k=>t[k]!==undefined).map(k=>[k,t[k]])));
}
function mergeJournal(current,incoming) {
  validateJournal(current);const clean=validateJournal(incoming),map=new Map(current.map(t=>[t.id,t]));
  for(const t of clean){const old=map.get(t.id);if(!old){map.set(t.id,t);continue;}
    if([...BASE,'confirmedAt'].some(k=>old[k]!==t[k]))throw new Error('Un’operazione esistente ha valori diversi. Nessun dato è stato sostituito.');
    if(old.closedAt!==null&&t.closedAt!==null&&['closedAt','pnl','exit','reason'].some(k=>old[k]!==t[k]))throw new Error('Le uscite registrate non coincidono. Nessun dato è stato sostituito.');
    if(old.closedAt===null&&t.closedAt!==null)map.set(t.id,t);
  }
  return validateJournal([...map.values()]).sort((a,b)=>a.openedAt-b.openedAt);
}
function parseBackup(raw) {
  if(!raw||raw.app!=='BTC Bussola'||raw.version!==1)throw new Error('Scegli un backup JSON esportato da BTC Bussola.');
  return validateJournal(raw.journal);
}

function planCostPolicy(ratio,isA25){
 const outside=ratio>.25;
 return {blocked:outside&&isA25,warning:outside&&!isA25?'Scenario manuale fuori dal filtro A25: i costi superano il 25% del movimento al target.':''};
}

// Independent experimental long-only setup. Never feeds the A25 monitor.
function quickEntry(analysis,{now,ask,fee=.0775,slip=.01,fresh=true,open=false,locked=false,requireTrend=true}={}){
 const wait=(reason,code)=>({status:'ATTENDERE',reason,code,ready:false});
 if(!fresh||!analysis||!Number.isFinite(now)||!Number.isFinite(ask)||ask<=0)return wait('Dati non aggiornati: nessun ingresso valutabile.','data');
 if(open)return wait('Hai una simulazione aperta: gestiscila prima di valutarne un’altra.','open');
 if(locked)return wait('Limite giornaliero del laboratorio raggiunto.','limit');
 const rows=analysis.series.m5?.closed;
 if(!rows||rows.length<30)return wait('Storico 5m insufficiente.','data');
 const last=rows.at(-1),confirmedAt=last.end+1;
 if(now<confirmedAt||now>=confirmedAt+300000)return wait('Attendo i dati della nuova chiusura 5m.','data');
 const previous=rows.slice(-4,-1),trigger=Math.max(...previous.map(b=>b.h));
 const av=atr(rows).at(-1),es=ema(rows,9),trend=last.c>es.at(-1)&&es.at(-1)>es.at(-2),breakout=last.c>trigger;
 if(!Number.isFinite(av)||av<=0)return wait('Volatilità non verificabile.','data');
 const nextTrigger=Math.max(...rows.slice(-3).map(b=>b.h));
 const context={trigger,nextTrigger,trend,breakout,confirmedAt,nextClose:confirmedAt+300000};
 if((requireTrend&&!trend)||!breakout)return {...wait(requireTrend&&!trend?'Tendenza 5m non rialzista. Aspetta una ripresa confermata.':'Manca la chiusura 5m sopra il massimo dei 15 minuti precedenti.',requireTrend&&!trend?'trend':'breakout'),...context};
 // Freeze all levels to the confirmation candle, never move target to accommodate costs.
 const stop=Math.min(...previous.map(b=>b.l),last.l)-.1*av;
 const maxEntry=last.c+.25*av,target=last.c+1.5*(last.c-stop),deadline=confirmedAt+120000,expires=confirmedAt+3600000;
 const levels={...context,stop,maxEntry,target,deadline,expires,entry:ask,minEntry:trigger};
 if(now>=deadline)return {...wait('Segnale scaduto: finestra di ingresso di 2 minuti terminata.','expired'),...levels};
 // If the breakout failed since confirmation it stays invalid, even after a bounce.
 const since=analysis.series.m1.all.filter(b=>b.t>=confirmedAt&&b.t<=now);
 if(since.some(b=>b.l<=trigger)||ask<=trigger)return {...wait('Rottura rientrata sotto la soglia: scenario invalidato.','invalid'),...levels};
 if(since.some(b=>b.h>=target)||ask>=target)return {...wait('Obiettivo già toccato: non inseguire il movimento.','target'),...levels};
 if(ask>maxEntry)return {...wait('Prezzo oltre il massimo ammesso: non inseguire.','high'),...levels};
 if(![fee,slip].every(v=>Number.isFinite(v)&&v>=0&&v<100))return {...wait('Inserisci costi validi nel piano.','costs'),...levels};
 if(!(stop>0&&stop<ask&&ask<target))return {...wait('Ingresso, stop e obiettivo non coerenti.','geometry'),...levels};
 const estimate=costs(ask,stop,target,fee,slip);
 if(estimate.reward<=0)return {...wait('Il target non copre i costi ipotizzati.','net'),...levels,estimate};
 return {status:'ENTRARE · SIMULAZIONE',ready:true,...levels,estimate,reason:trend?'Chiusura sopra il range e tendenza 5m rialzista. Scenario da testare, senza vantaggio dimostrato.':'Chiusura sopra il range senza conferma EMA. Variante solo per il test.',warning:estimate.rr<1?'Margine netto inferiore alla perdita pianificata: rapporto netto sotto 1.':estimate.ratio>.25?'Costi oltre il 25% del movimento: margine ridotto.':''};
}

const PAPER_POLICY={version:'breve5m-costs-v2',name:'Breve 5m V2 · margine netto',minNetRR:1,maxCostRatio:.25};
function applyPaperPolicy(q){
 if(!q.ready)return q;
 const e=q.estimate||costs(q.entry,q.stop,q.target);
 if(!Number.isFinite(e.rr)||e.rr<PAPER_POLICY.minNetRR)return {...q,ready:false,status:'ATTENDERE',code:'net_rr',reason:'Il guadagno netto al target è inferiore alla perdita allo stop. Ingresso escluso dalla V2.'};
 if(!Number.isFinite(e.ratio)||e.ratio>PAPER_POLICY.maxCostRatio)return {...q,ready:false,status:'ATTENDERE',code:'cost_share',reason:'I costi superano il 25% del movimento fino al target. Ingresso escluso dalla V2.'};
 return {...q,policyVersion:PAPER_POLICY.version};
}
function activatePaperPolicy(a,now){
 if(a.policy?.version===PAPER_POLICY.version||a.open)return false;
 a.policy={...PAPER_POLICY,startedAt:now,startBalance:a.balance,startTradeCount:a.trades.length};return true;
}
function paperPolicyView(a){
 if(!a.policy)return null;
 const trades=a.trades.slice(a.policy.startTradeCount);
 return {...a.policy,closedTrades:trades.length,realizedEUR:trades.reduce((v,t)=>v+t.pnlEUR,0),costEUR:trades.reduce((v,t)=>v+t.costEUR,0)};
}
function paperRiskView(a,now){
 const sameDay=a.day===Math.floor(now/86400000),base=sameDay?a.dayBase:a.balance,pnl=sameDay?a.dayPnl:0,stops=sameDay?a.dayStops:0;
 const remaining=Math.max(0,base*.005+Math.min(0,pnl));
 return {remainingEUR:remaining/a.fxStart,stops,locked:stops>=2||remaining<=1e-8,resetsAt:(Math.floor(now/86400000)+1)*86400000};
}

// Presentation only: it never changes eligibility, levels, or deadlines.
function quickView(q){
 if(q.ready)return {tone:'ready',title:'Scenario pronto',reason:'Conferma 5m completata. Valuta il piano entro la finestra indicata.',next:'Calcola importo e rischio prima di valutare l’ingresso.',action:null};
 const states={
 data:['DATI DA VERIFICARE','Attendi dati aggiornati prima di valutare un ingresso.','Aggiorna i dati','refresh'],
 open:['SIMULAZIONE APERTA','Gestisci la simulazione già registrata nel Piano.','Apri la simulazione','plan'],
 limit:['STOP PER OGGI','Il limite giornaliero del laboratorio è raggiunto.','Rivedi il rischio nel Piano','plan'],
 trend:['ATTENDERE','La tendenza 5m non è ancora rialzista.','Aspetta tendenza rialzista e chiusura 5m sopra la soglia.'],
 breakout:['ATTENDERE','La tendenza è rialzista, manca la conferma del prezzo.','Aspetta che una candela 5m chiuda sopra la soglia.'],
 expired:['SCADUTO','La finestra di due minuti è terminata.','Aspetta una nuova conferma 5m.'],
 invalid:['INVALIDATO','Il prezzo è rientrato sotto la soglia dopo la conferma.','Aspetta una nuova conferma 5m.'],
 target:['MOVIMENTO GIÀ AVVENUTO','Il prezzo ha già raggiunto il target di questo scenario.','Aspetta un nuovo scenario.'],
 high:['NON INSEGUIRE','Il prezzo supera il massimo ammesso dal piano.','Se lo scenario resta valido, attendi il rientro nella fascia.'],
 costs:['COSTI DA VERIFICARE','Commissioni o slippage non sono validi.','Correggi i costi nel Piano','plan'],
 net_rr:['MARGINE NETTO TROPPO BASSO','Il target netto offre meno della perdita allo stop.','Aspetta una nuova conferma con rapporto netto almeno 1.'],
 cost_share:['COSTI ECCESSIVI','I costi assorbono oltre il 25% del movimento al target.','Aspetta un nuovo scenario con più margine.'],
 net:['MARGINE INSUFFICIENTE','Il target non copre i costi ipotizzati.','Aspetta un nuovo scenario con margine sufficiente.'],
 geometry:['ATTENDERE','Ingresso, stop e target non formano un piano valido.','Aspetta un nuovo scenario.']
 };
 const [title,reason,next,action]=states[q.code]||['ATTENDERE',q.reason,'Aspetta la prossima verifica.'];
 return {tone:q.code==='data'?'unknown':'wait',title,reason,next,action};
}

// Presentation of the existing Breve 5m V2 plan. No new entry rules or forecasts.
const STEP=300000;
function longPlanView(analysis,q,{now,fresh=false,quote}={}){
 const empty={now,mode:'empty',bars:[],plan:null,threshold:null,quote:null,message:'Aggiorna i dati per vedere il piano long.'};
 if(!fresh||!analysis||!Number.isFinite(now)||!Number.isFinite(quote)||quote<=0)return empty;
 const rows=analysis.series?.m5?.all||analysis.series?.m5?.closed;
 if(!Array.isArray(rows)||rows.length<4)return empty;
 if(rows.some((b,i)=>!b||![b.t,b.end,b.o,b.h,b.l,b.c].every(Number.isFinite)||b.t%STEP||b.end!==b.t+STEP-1||b.t>now||b.l<=0||b.h<Math.max(b.o,b.c)||b.l>Math.min(b.o,b.c)||(i&&b.t!==rows[i-1].t+STEP)))return empty;
 const last=rows.filter(b=>b.end<now).at(-1);
 if(last?.end!==Math.floor(now/STEP)*STEP-1)return {...empty,message:'Attendo i dati della nuova chiusura 5m.'};
 if(Number.isFinite(q?.confirmedAt)&&q.confirmedAt!==last.end+1)return {...empty,message:'Attendo il piano della nuova chiusura 5m.'};
 const base={now,bars:rows,quote,plan:null,threshold:null,mode:'blocked',message:quickView(q||{code:'data'}).reason};
 const estimate=q?.estimate;
 const ready=!!q?.ready&&q.trend===true&&q.breakout===true&&q.confirmedAt===last.end+1&&
  [q.minEntry,q.maxEntry,q.entry,q.stop,q.target,q.deadline,q.expires].every(Number.isFinite)&&
  q.stop>0&&q.stop<q.minEntry&&q.minEntry<q.entry&&q.entry<=q.maxEntry&&q.maxEntry<q.target&&
  now>=q.confirmedAt&&now<q.deadline&&now<q.expires&&
  Number.isFinite(estimate?.rr)&&estimate.rr>=1&&Number.isFinite(estimate?.ratio)&&estimate.ratio<=.25&&estimate.ratio>=0&&estimate.reward>0;
 if(ready)return {...base,mode:'active',message:'Conferma 5m presente: valuta il long soltanto nella fascia blu.',plan:{minEntry:q.minEntry,maxEntry:q.maxEntry,stop:q.stop,target:q.target,deadline:q.deadline,expires:q.expires,confirmedAt:q.confirmedAt}};
 const code=q?.ready?'expired':q?.code;
 const prepare=['trend','breakout','expired','invalid','target'].includes(code);
 if(prepare&&Number.isFinite(q?.nextTrigger)&&q.nextTrigger>0){
  const messages={trend:'Aspetta una chiusura 5m sopra la linea gialla e una tendenza rialzista.',breakout:'Aspetta una chiusura 5m sopra la linea gialla.',expired:'Piano scaduto: aspetta una nuova conferma sopra la linea gialla.',invalid:'Rottura invalidata: aspetta una nuova conferma sopra la linea gialla.',target:'Il vecchio obiettivo è già stato toccato. Aspetta una nuova conferma.'};
  return {...base,mode:'watch',threshold:q.nextTrigger,message:messages[code]};
 }
 if(q?.ready)return {...base,message:'Piano non più verificabile: nessun ingresso attivo.'};
 return base;
}

// Presentation of the existing short-term spot plan, independent of direction percentages.
function homeDecision(q,visual,{open=false,fresh=false,now}={}){
 const state=(title,why,next,action=null,tone='wait')=>({title,why,next,action,tone});
 if(open)return state('Gestisci la simulazione',fresh?'Hai già una simulazione aperta.':'Hai una simulazione aperta, ma il prezzo va aggiornato.','Rivedi lo stop, l’obiettivo e la scadenza nel Piano.','plan');
 if(!fresh||q.code==='data'||visual.mode==='empty')
  return state('Dati da aggiornare','Manca un prezzo recente o l’ultima chiusura a 5 minuti.','Attendi dati verificati.','refresh','unknown');
 if(q.ready&&visual.mode==='active'&&visual.plan&&now<visual.plan.deadline)
  return state('Valuta il long','La candela a 5 minuti ha confermato e il prezzo è nella fascia.','Controlla stop e obiettivo, poi calcola importo e rischio.',null,'ready');
 const wait=(why,next='Aspetta una nuova conferma a 5 minuti.')=>state('Attendi',why,next);
 switch(q.code){
  case 'trend':return wait('La tendenza a 5 minuti non è rialzista.','Aspetta una ripresa e una chiusura sopra la soglia indicata.');
  case 'breakout':return wait('La tendenza a 5 minuti è rialzista, ma il prezzo non ha confermato.','Serve una chiusura a 5 minuti sopra la soglia indicata.');
  case 'high':return wait('Il prezzo supera il massimo della fascia.','Non inseguire. Aspetta un eventuale rientro prima della scadenza.');
  case 'expired':return wait('La finestra d’ingresso è scaduta.');
  case 'invalid':return wait('Il prezzo è tornato sotto la soglia dopo la conferma.');
  case 'target':return wait('Il prezzo ha già toccato l’obiettivo del piano.');
  case 'limit':return state('Stop per oggi','Hai raggiunto il limite giornaliero della simulazione.','Controlla il rischio residuo nel Piano.','plan');
  case 'costs':return state('Verifica i costi','Commissioni o slippage non sono validi.','Correggi i valori nel Piano prima di considerare un ingresso.','plan');
  case 'cost_share':return wait('I costi stimati assorbono troppo del movimento verso l’obiettivo.','Aspetta un piano con più margine.');
  case 'net_rr':
  case 'net':return wait('Il margine dopo i costi è insufficiente.','Aspetta un piano con più margine.');
  default:return wait('Non c’è un piano con livelli verificati.');
 }
}


function spotLongDecision(analysis,{now,ask,quote,fresh,fee,slip,open=false,locked=false}){
 const q=applyPaperPolicy(quickEntry(analysis,{now,ask,fee,slip,fresh,open,locked}));
 const visual=longPlanView(analysis,q,{now,fresh,quote});
 const home=homeDecision(q,visual,{now,fresh,open});
 return {q,visual,home};
}


const LONG_MINUTE=60_000, LONG_CANDLE=5*LONG_MINUTE;
const LONG_BINANCE='https://data-api.binance.vision/api/v3/';
const LONG_BASE={strategy:'Breve 5m V2',symbol:'BTCUSDT',source:'Binance Spot'};
const noLong=(status='Attendi')=>({...LONG_BASE,status});

async function loadPublicLong({fetcher=fetch,clock=Date.now}={}){
 try{
  const started=clock();
  const signal=AbortSignal.timeout(6500);
  const read=async pathname=>{
   const r=await fetcher(LONG_BINANCE+pathname,{signal,cache:'no-store',redirect:'error'});
   if(!r.ok)throw Error('Fonte non disponibile');
   return r.json();
  };
  const [book,ticker,rows]=await Promise.all([
   read('ticker/bookTicker?symbol=BTCUSDT'),read('ticker/24hr?symbol=BTCUSDT'),
   read('klines?symbol=BTCUSDT&interval=1m&limit=1000')
  ]);
  const time=await read('time');
  const responseAt=clock(), marketAt=time.serverTime, priceAt=ticker.closeTime;
  const bid=Number(book.bidPrice),ask=Number(book.askPrice),quote=Number(ticker.lastPrice);
  if(book.symbol!=='BTCUSDT'||ticker.symbol!=='BTCUSDT'||!(bid>0&&ask>=bid&&ask/bid<1.01&&quote>0&&Number(book.askQty)>0)
    ||![marketAt,priceAt].every(Number.isSafeInteger)||Math.abs(marketAt-responseAt)>10_000
    ||marketAt-priceAt>20_000||marketAt-priceAt< -5_000||responseAt-started>7000
    ||!snapshotFresh({time,ticker},Math.max(0,responseAt-started))
    ||!Array.isArray(rows)||rows.length!==1000)return noLong('Dati da aggiornare');
  const minute=candles(rows,marketAt,LONG_MINUTE);
  if(minute.all.at(-1)?.t!==Math.floor(marketAt/LONG_MINUTE)*LONG_MINUTE)return noLong('Dati da aggiornare');
  const series={m1:minute,m5:fiveMinuteSeries(minute.all,marketAt)};
  const {home,visual,q}=spotLongDecision({series},{now:marketAt,ask,quote,fresh:true});
  const p=visual.plan;
  if(home.title!=='Valuta il long'||!p)return noLong(home.title);
  if(p.confirmedAt!==Math.floor(marketAt/LONG_CANDLE)*LONG_CANDLE||
    clock()>=p.deadline)return noLong();
  return {...LONG_BASE,status:home.title,policy:q.policyVersion,closed:true,checkedAt:marketAt,priceAt,price:quote,ask,
   confirmedAt:p.confirmedAt,entryLow:p.minEntry,entryHigh:p.maxEntry,sl:p.stop,tp:p.target};
 }catch{return noLong('Dati da aggiornare');}
}

return loadPublicLong;
})();
/* BTC Bussola: Cloudflare Worker da incollare in Edit code. Nessuna dipendenza. */
const PLAN='https://btc-bussola-iphone.lorenzotomai.chatgpt.site/';
const MIN=60_000, STEP=5*MIN, WINDOW=2*MIN;
const SETUP_MAX=10*MIN;
const security={'cache-control':'no-store','x-content-type-options':'nosniff','referrer-policy':'no-referrer'};
const reply=(data,status=200)=>Response.json(data,{status,headers:security});
const enc=new TextEncoder();
const num=new Intl.NumberFormat('it-IT',{minimumFractionDigits:2,maximumFractionDigits:2});
const time=new Intl.DateTimeFormat('it-IT',{timeZone:'Europe/Rome',day:'2-digit',month:'2-digit',year:'numeric',hour:'2-digit',minute:'2-digit',hourCycle:'h23'});

function configured(env){
 return Boolean(env.DB&&/^[1-9]\d{5,19}:[A-Za-z0-9_-]{20,}$/.test(env.TELEGRAM_BOT_TOKEN||'')
  &&typeof env.SETUP_CODE==='string'&&env.SETUP_CODE.length>=20&&env.SETUP_CODE.length<=128);
}
async function permitted(req,env){
 const auth=req.headers.get('authorization');
 if(!auth?.startsWith('Bearer ')||auth.length>135)return false;
 const a=await crypto.subtle.digest('SHA-256',enc.encode(auth.slice(7)));
 const b=await crypto.subtle.digest('SHA-256',enc.encode(env.SETUP_CODE));
 if(typeof crypto.subtle.timingSafeEqual==='function')return crypto.subtle.timingSafeEqual(a,b);
 return new Uint8Array(a).reduce((diff,value,i)=>diff|(value^new Uint8Array(b)[i]),0)===0;
}
async function init(db){
 await db.prepare('CREATE TABLE IF NOT EXISTS btc_mobile (id INTEGER PRIMARY KEY CHECK(id=1),chat_id TEXT,challenge TEXT,challenge_at INTEGER,last_confirm INTEGER NOT NULL DEFAULT 0,last_check INTEGER,last_state TEXT,last_test INTEGER NOT NULL DEFAULT 0)').run();
 await db.prepare('INSERT OR IGNORE INTO btc_mobile (id) VALUES (1)').run();
}
const state=db=>db.prepare('SELECT * FROM btc_mobile WHERE id=1').first();
const changed=r=>r.meta?.changes===1;

async function telegram(env,method,data,fetcher=fetch){
 try{
  const r=await fetcher('https://api.telegram.org/bot'+env.TELEGRAM_BOT_TOKEN+'/'+method,{
   method:'POST',headers:{'content-type':'application/json'},body:JSON.stringify(data),
   redirect:'error',signal:AbortSignal.timeout(6000)
  });
  const result=await r.json();
  if(!r.ok||result.ok!==true)return null;
  return result.result;
 }catch{return null;}
}

function eligible(p,now){
 return p?.status==='Valuta il long'&&p.symbol==='BTCUSDT'&&p.strategy==='Breve 5m V2'&&p.policy==='breve5m-costs-v2'
  &&p.source==='Binance Spot'&&p.closed===true
  &&[now,p.checkedAt,p.priceAt,p.confirmedAt].every(Number.isSafeInteger)
  &&p.confirmedAt===Math.floor(now/STEP)*STEP&&p.checkedAt>=p.confirmedAt
  &&p.checkedAt<=now+2000&&now-p.checkedAt<=15_000&&p.priceAt<=p.checkedAt+5000&&now-p.priceAt<=25_000
  &&now+8000<p.confirmedAt+WINDOW
  &&[p.price,p.ask,p.entryLow,p.entryHigh,p.sl,p.tp].every(Number.isFinite)
  &&p.price>0&&p.sl>0&&p.sl<p.entryLow&&p.entryLow<p.ask&&p.ask<=p.entryHigh&&p.entryHigh<p.tp
  &&num.format(p.entryLow)!==num.format(p.entryHigh);
}

const alertText=p=>[
 'BTC/USDT • LONG in simulazione',
 'Entry: '+num.format(p.entryLow)+' – '+num.format(p.entryHigh)+' USDT',
 'SL: '+num.format(p.sl)+' USDT',
 'TP: '+num.format(p.tp)+' USDT',
 'Conferma 5m: '+time.format(p.confirmedAt)+' (Italia)',
 'Binance Spot: '+num.format(p.price)+' USDT · '+time.format(p.priceAt)+' (Italia)',
 'Esecuzione Bybit EU non verificata.',
 'Piano: '+PLAN
].join('\n');

async function check(env,{clock=Date.now,fetcher=fetch}={}){
 if(!configured(env))return;
 const now=clock(),inside=now%STEP<WINDOW-8000;
 const record=last=>env.DB.prepare('UPDATE btc_mobile SET last_check=?,last_state=? WHERE id=1 AND (last_check IS NULL OR last_check<=?)').bind(now,last,now).run();
 const current=await state(env.DB);
 if(!current?.chat_id){await record('Unisci prima Telegram');return;}
 if(!inside){await record('Fuori dalla finestra di verifica');return;}
 if(current.last_confirm>=Math.floor(now/STEP)*STEP){await record('Scenario già elaborato per questa candela');return;}
 const p=await loadPublicLong({fetcher,clock});
 if(!eligible(p,clock())){await record(p?.status==='Attendi'?'Attendi: nessun LONG':p?.status==='Dati da aggiornare'?'Dati non aggiornati':'Nessun LONG valido nella finestra');return;}
 // Claim atomico prima di inviare. Nessun retry se l'esito di Telegram è incerto.
 const claim=await env.DB.prepare('UPDATE btc_mobile SET last_confirm=? WHERE id=1 AND chat_id=? AND last_confirm<?').bind(p.confirmedAt,current.chat_id,p.confirmedAt).run();
 if(!changed(claim))return;
 if(!eligible(p,clock())){await record('Finestra terminata prima dell’invio');return;}
 const message=await telegram(env,'sendMessage',{chat_id:current.chat_id,text:alertText(p),link_preview_options:{is_disabled:true}},fetcher);
 await record(message?'Telegram ha accettato il LONG':'Invio non confermato da Telegram');
}

const screen='<!doctype html><html lang="it"><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">'+
 '<title>Collega BTC Avvisi</title><style>:root{color-scheme:dark;font:17px system-ui;background:#0e151d;color:#eef6fa}body{margin:0}main{max-width:37rem;margin:auto;padding:1.5rem 1rem}h1{font-size:2rem}p{line-height:1.5;color:#c1d0d9}label{display:block;margin-bottom:.4rem}input,button{box-sizing:border-box;font:inherit;min-height:48px;border-radius:.65rem;margin:.25rem 0;padding:.6rem .8rem}input{width:100%;border:1px solid #63808e;background:#18242c;color:white}button{width:100%;background:#c4f391;color:#102008;border:0;font-weight:650}button[disabled]{opacity:.6}#esito{white-space:pre-wrap;overflow-wrap:anywhere;min-height:4rem}#comando{margin:.5rem 0;color:#e8ffca}.s{background:#263a46;color:#fff}</style>'+
 '<main><h1>Collega BTC Avvisi</h1><p>Inserisci il codice personale che hai salvato come <b>SETUP_CODE</b> su Cloudflare.</p>'+
 '<label for="key">Codice personale</label><input id="key" type="password" maxlength="128" autocomplete="off" autocapitalize="none" spellcheck="false">'+
 '<button id="generate">Genera codice Telegram</button><div id="abbinamento" hidden><label for="comando">Invia questo messaggio al tuo bot in una chat privata</label><input id="comando" readonly><button class="s" id="copy">Copia messaggio</button><button id="pair">Ho inviato il codice</button></div>'+
 '<button class="s" id="test">Invia notifica di prova</button><button class="s" id="status">Controlla stato</button><p id="esito" role="status" aria-live="polite"></p></main>'+
 '<script>const e=id=>document.getElementById(id);async function run(action){const out=e("esito"),key=e("key").value.trim();if(!key){out.textContent="Inserisci il codice personale.";return;}const bs=[...document.querySelectorAll("button")];bs.forEach(b=>b.disabled=true);out.textContent="Verifica in corso…";try{const r=await fetch("/setup",{method:"POST",headers:{authorization:"Bearer "+key,"content-type":"application/json"},body:JSON.stringify({action})});const d=await r.json();out.textContent=d.message;if(d.command){e("comando").value=d.command;e("abbinamento").hidden=false;}if(action==="pair"&&r.ok){e("abbinamento").hidden=true;e("comando").value="";}}catch{out.textContent="Connessione non disponibile. Riprova."; }finally{bs.forEach(b=>b.disabled=false);}} for(const a of ["generate","pair","test","status"])e(a).onclick=()=>run(a);e("copy").onclick=async()=>{try{await navigator.clipboard.writeText(e("comando").value);e("esito").textContent="Messaggio copiato.";}catch{e("comando").select();e("esito").textContent="Tieni premuto sul messaggio e tocca Copia.";}};</script>';

async function setup(req,env){
 // Nessuna informazione sull’istanza per richieste senza codice.
 if(!configured(env))return reply({message:'Manca DB, TELEGRAM_BOT_TOKEN o SETUP_CODE. Controlla la configurazione su Cloudflare.'},503);
 if(!await permitted(req,env))return reply({message:'Codice personale errato.'},401);
 if(!req.headers.get('content-type')?.startsWith('application/json'))return reply({message:'Richiesta non valida.'},400);
 const reader=req.body?.getReader();
 if(!reader)return reply({message:'Richiesta non valida.'},400);
 const decoder=new TextDecoder();let raw='',size=0;
 for(;;){const {value,done}=await reader.read();if(done)break;size+=value.length;
  if(size>256){await reader.cancel();return reply({message:'Richiesta non valida.'},400);}raw+=decoder.decode(value,{stream:true});}
 let action;
 try{action=JSON.parse(raw+decoder.decode())?.action;}catch{return reply({message:'Richiesta non valida.'},400);}
 if(!['generate','pair','test','status'].includes(action))return reply({message:'Operazione non disponibile.'},400);
 await init(env.DB);
 const s=await state(env.DB),now=Date.now();
 if(action==='status')return reply({message:(s.chat_id?'Telegram collegato.':'Telegram da collegare.')
  +(s.last_check?'\nUltimo controllo: '+time.format(s.last_check)+' · '+s.last_state+'.':'\nNessun controllo automatico registrato. Verifica il Cron Trigger e attendi la sua attivazione.')});
 if(action==='generate'){
  if(s.chat_id)return reply({message:'Telegram è già collegato. Puoi inviare una prova.'});
  const code=Array.from(crypto.getRandomValues(new Uint8Array(8)),v=>v.toString(16).padStart(2,'0')).join('');
  const r=await env.DB.prepare('UPDATE btc_mobile SET challenge=?,challenge_at=? WHERE id=1 AND chat_id IS NULL').bind(code,now).run();
  if(!changed(r))return reply({message:'Telegram è già collegato.'},409);
  return reply({message:'Apri il tuo bot in Telegram, tocca Avvia e inviagli il messaggio qui sopra.',command:'/collega '+code});
 }
 if(action==='pair'){
  if(s.chat_id)return reply({message:'Telegram è già collegato.'});
  if(!s.challenge||now-s.challenge_at>=SETUP_MAX)return reply({message:'Genera un nuovo codice Telegram.'},409);
  const updates=await telegram(env,'getUpdates',{limit:100,timeout:0,allowed_updates:['message']});
  if(!Array.isArray(updates))return reply({message:'Telegram non risponde al bot. Verifica il token e usa un bot nuovo, senza altre integrazioni.'},502);
  const match=updates.map(u=>u.message).find(m=>m?.chat?.type==='private'&&m.text==='/collega '+s.challenge&&
   Number.isSafeInteger(m.chat.id)&&m.chat.id>0&&m.date*1000>=s.challenge_at-1000);
  if(!match)return reply({message:'Messaggio non trovato. Controlla di averlo inviato nella chat privata del bot giusto, poi riprova.'},404);
  const r=await env.DB.prepare('UPDATE btc_mobile SET chat_id=?,challenge=NULL,challenge_at=NULL WHERE id=1 AND chat_id IS NULL AND challenge=? AND challenge_at>?').bind(String(match.chat.id),s.challenge,Date.now()-SETUP_MAX).run();
  if(!changed(r))return reply({message:'Codice scaduto o sostituito. Generane uno nuovo oppure controlla lo stato.'},409);
  return reply({message:'Telegram collegato. Ora prova la ricezione su iPhone.'});
 }
 if(!s.chat_id)return reply({message:'Collega prima la chat privata del bot.'},409);
 const claim=await env.DB.prepare('UPDATE btc_mobile SET last_test=? WHERE id=1 AND last_test<?').bind(now,now-MIN).run();
 if(!changed(claim))return reply({message:'Aspetta un minuto prima di ripetere la prova.'},429);
 const msg=await telegram(env,'sendMessage',{chat_id:s.chat_id,text:'BTC Avvisi • Notifica di prova. Il collegamento è attivo. Questo messaggio non è un segnale LONG.'});
 return msg?reply({message:'Telegram ha accettato la prova. Controlla che l’avviso compaia sul tuo iPhone.'}):reply({message:'Telegram non ha confermato la prova. Apri la chat del bot e controlla che non sia bloccato.'},502);
}

export default {
 async fetch(req,env){
  const path=new URL(req.url).pathname;
  if(req.method==='GET'&&path==='/')return new Response(screen,{headers:{...security,'content-type':'text/html; charset=utf-8','content-security-policy':"default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; connect-src 'self'; form-action 'none'; frame-ancestors 'none'; base-uri 'none'"}});
  if(req.method==='POST'&&path==='/setup'){
   try{return await setup(req,env);}catch{return reply({message:'Configurazione non disponibile. Verifica che il database D1 sia collegato con nome DB.'},503);}
  }
  return reply({message:'Pagina non disponibile.'},404);
 },
 async scheduled(_event,env,ctx){
  ctx.waitUntil(check(env).catch(()=>console.warn('BTC Avvisi: controllo non riuscito; verifica il database e apri il pannello per inizializzarlo.')));
 }
};

