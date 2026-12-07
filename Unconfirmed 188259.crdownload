/* Mimo: service worker para notificações push */
self.addEventListener('install',()=>self.skipWaiting());
/* Offline: rede primeiro; se falhar, usa a última cópia guardada (página, ícones e bibliotecas) */
const CN='mimo-v1',CDN=['cdn.jsdelivr.net','unpkg.com','cdnjs.cloudflare.com'];
self.addEventListener('fetch',e=>{const r=e.request;if(r.method!=='GET')return;let u;try{u=new URL(r.url)}catch(x){return}
  if(!(u.origin===self.location.origin||CDN.includes(u.hostname)))return;
  e.respondWith(fetch(r).then(res=>{if(res&&res.ok&&(res.type==='basic'||res.type==='cors')){const c=res.clone();caches.open(CN).then(x=>x.put(r,c)).catch(()=>{})}return res}).catch(()=>caches.match(r,{ignoreSearch:r.mode==='navigate'}).then(m=>m||(r.mode==='navigate'?caches.match('./')||caches.match('index.html'):undefined)||Response.error())))});
self.addEventListener('activate',e=>e.waitUntil(self.clients.claim()));
self.addEventListener('push',e=>{
  let d={};try{d=e.data?e.data.json():{}}catch(x){d={title:'Mimo',body:e.data?e.data.text():''}}
  e.waitUntil(self.registration.showNotification(d.title||'Mimo',{body:d.body||'',icon:'icon-192.png',badge:'icon-192.png',tag:d.tag||undefined,data:{url:d.url||'./'}}));
});
self.addEventListener('notificationclick',e=>{
  e.notification.close();
  const u=new URL((e.notification.data&&e.notification.data.url)||'./',self.registration.scope).href;
  e.waitUntil(self.clients.matchAll({type:'window',includeUncontrolled:true}).then(L=>{
    for(const c of L){if('focus' in c){c.navigate&&c.navigate(u).catch(()=>{});return c.focus()}}
    return self.clients.openWindow(u);
  }));
});
