<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Pane View Windows | Windows, installed right</title>
<meta name="description" content="Window replacement, installation and repair. Request a work order online.">
<!-- Link preview on Facebook and other apps. Use a full https:// image address once the site is live. -->
<meta property="og:title" content="Pane View Windows">
<meta property="og:description" content="Window replacement, installation and repair.">
<meta property="og:type" content="website">
<meta property="og:image" content="https://example.com/share-image.jpg">
<style>
:root{--ink:#111820;--muted:#56616d;--paper:#fff;--soft:#f2f4f5;--line:#d9dee3;--accent:#1446a0}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font:17px/1.6 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;color:var(--ink);background:var(--paper)}
a{color:inherit}
.wrap{max-width:1120px;margin:0 auto;padding:0 24px}
h1,h2,h3{line-height:1.1;letter-spacing:-.02em}
h1{font-size:clamp(2.6rem,7vw,5.2rem);font-weight:800}
h2{font-size:clamp(1.9rem,4vw,3rem);margin-bottom:16px}
h3{font-size:1.2rem;margin-bottom:8px}
.lead{font-size:1.2rem;color:var(--muted);max-width:34em}
.kicker{font-size:.8rem;font-weight:700;letter-spacing:.16em;text-transform:uppercase;color:var(--accent);margin-bottom:14px}

header{position:sticky;top:0;background:var(--paper);border-bottom:1px solid var(--line);z-index:10}
header .wrap{display:flex;align-items:center;justify-content:space-between;gap:16px;min-height:68px;flex-wrap:wrap}
.logo{font-weight:800;text-decoration:none;text-transform:uppercase;letter-spacing:.04em}
nav{display:flex;gap:22px;flex-wrap:wrap;padding:8px 0}
nav a{text-decoration:none;font-size:.95rem;padding:4px 0;border-bottom:2px solid transparent}
nav a[aria-current]{border-color:var(--accent)}

.btn{display:inline-block;padding:14px 26px;border:2px solid var(--ink);background:var(--ink);color:#fff;font:inherit;font-weight:600;text-decoration:none;cursor:pointer}
.btn:hover{background:var(--accent);border-color:var(--accent)}
.btn.alt{background:transparent;color:var(--ink)}
.btn.alt:hover{color:#fff;background:var(--ink);border-color:var(--ink)}
.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:32px}
:focus-visible{outline:3px solid var(--accent);outline-offset:2px}

section{padding:88px 0;border-bottom:1px solid var(--line)}
.soft{background:var(--soft)}
.split{display:grid;grid-template-columns:1.2fr 1fr;gap:64px;align-items:center}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--line);border:1px solid var(--line);margin-top:40px}
.cell{background:var(--paper);padding:32px}
.cell p{color:var(--muted)}
.num{font-weight:800;color:var(--accent);margin-bottom:28px}

/* Window illustration. Swap for a photo: <img src="hero.jpg" alt="..."> */
.window{aspect-ratio:4/5;border:14px solid var(--ink);display:grid;grid-template-columns:1fr 1fr;grid-template-rows:1fr 1fr;gap:10px;background:var(--ink)}
.window i{background:linear-gradient(135deg,#dbe8f4 0 42%,#f3f8fc 42% 55%,#c5d8ea 55%)}
.photo{aspect-ratio:4/3;display:grid;place-items:center;text-align:center;padding:16px;border:1px dashed #9aa5b1;background:var(--soft);color:var(--muted)}

.band{background:var(--ink);color:#fff}
.band .lead{color:#c3ccd5}
.band .btn{background:#fff;color:var(--ink);border-color:#fff}

.posts{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;margin-top:40px}
.post{border:1px solid var(--line);background:var(--paper);display:flex;flex-direction:column}
.art{aspect-ratio:1;display:flex;align-items:flex-end;padding:24px;font-size:2rem;font-weight:800;line-height:1.05;color:#fff;background:var(--ink)}
.art.b{background:var(--accent)}
.art.c{background:#dbe8f4;color:var(--ink)}
.post p{padding:16px 20px;flex:1}
.post button{border:0;border-top:1px solid var(--line);background:none;padding:12px;font:inherit;font-weight:600;cursor:pointer}

form,.fields{display:grid;grid-template-columns:1fr 1fr;gap:18px}
form{margin-top:36px}
label{display:block;font-size:.9rem;font-weight:600}
input,select,textarea{width:100%;margin-top:6px;padding:12px;border:1px solid #9aa5b1;background:#fff;color:var(--ink);font:inherit;font-weight:400}
textarea{resize:vertical}
.full{grid-column:1/-1}
#result{margin-top:28px;border:2px solid var(--accent);padding:24px;background:#fff}
#result pre{white-space:pre-wrap;font:inherit;margin:14px 0}
canvas{width:100%;height:auto;border:1px solid var(--line)}

footer{padding:56px 0;font-size:.95rem}
footer .wrap{display:flex;justify-content:space-between;gap:32px;flex-wrap:wrap}
footer a{margin-right:16px}
[hidden]{display:none!important}
.page{scroll-margin-top:68px}
.intro{min-height:calc(100vh - 69px);min-height:calc(100svh - 69px);display:flex;align-items:center}
.intro>.wrap{width:100%}
h2.big{font-size:clamp(2.6rem,7vw,5.2rem);font-weight:800;margin:0}
#thumbs{display:flex;gap:10px;flex-wrap:wrap}
#thumbs:empty{display:none}
#thumbs img{width:88px;height:88px;object-fit:cover;border:1px solid var(--line)}
#progress{position:absolute;left:0;bottom:-1px;width:100%;height:3px;background:var(--accent);transform:scaleX(0);transform-origin:left}
nav a{transition:border-color .3s}
.btn{transition:background .25s,color .25s,border-color .25s,transform .25s}
.btn:hover{transform:translateY(-2px)}
.post{transition:transform .35s,box-shadow .35s}
.post:hover{transform:translateY(-6px);box-shadow:0 18px 40px rgba(17,24,32,.12)}
.reveal{opacity:0;transform:translateY(36px);transition:opacity .8s ease,transform .8s cubic-bezier(.2,.7,.2,1)}
.reveal.in{opacity:1;transform:none}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}*{transition:none!important}}

@media(max-width:800px){
 .page{scroll-margin-top:106px}
 .intro{min-height:0}
 section{padding:56px 0}
 .split,.grid,.posts{grid-template-columns:1fr}
 .split{gap:40px}
 form{grid-template-columns:1fr}
}
</style>
</head>
<body>

<header>
 <div id="progress"></div>
 <div class="wrap">
  <a class="logo" href="#about" data-c="name">Pane View Windows</a>
  <nav aria-label="Main">
   <a href="#about">About Us</a>
   <a href="#services">Services</a>
   <a href="#social">Social</a>
   <a href="#work-order">Work Order</a>
  </nav>
 </div>
</header>

<main>

<!-- ============ ABOUT US ============ -->
<div class="page" id="about">
 <section class="intro">
  <div class="wrap split">
   <div>
    <p class="kicker">About us</p>
    <h1>Local people. Careful work.</h1>
    <p class="lead"><span data-c="name">Pane View Windows</span> was founded in [year] by [founder name] to give <span data-c="area">Your City</span> homeowners a straightforward way to get windows replaced and repaired.</p>
    <p style="margin-top:18px">[Two or three sentences of your story: why you started, who is on the crew, and the kind of jobs you take on most.]</p>
   </div>
   <div class="photo">Team or job-site photo<br>(replace this box)</div>
  </div>
 </section>

 <section class="soft">
  <div class="wrap">
   <p class="kicker">How we work</p>
   <h2>What you can expect</h2>
   <div class="grid">
    <div class="cell"><h3>A clear quote</h3><p>Scope and price in writing before work begins.</p></div>
    <div class="cell"><h3>A tidy site</h3><p>Floors covered, debris hauled away, glass cleaned.</p></div>
    <div class="cell"><h3>Follow-through</h3><p>[Describe your warranty and what happens if something is not right.]</p></div>
   </div>
   <p style="margin-top:32px"><strong>License and insurance:</strong> [license number and coverage details]</p>
  </div>
 </section>
</div>

<!-- ============ HOME ============ -->
<div class="page" id="services">
 <section>
  <div class="wrap split">
   <div>
    <p class="kicker">Windows · <span data-c="area">Your City</span></p>
    <h2 class="big">See the difference.</h2>
    <p class="lead" style="margin-top:20px">Replacement, installation and repair, done cleanly and explained plainly.</p>
    <div class="actions">
     <a class="btn" href="#work-order">Request work</a>
     <a class="btn alt" href="#social">See our work</a>
    </div>
   </div>
   <div class="window" role="img" aria-label="Illustration of a four-pane window"><i></i><i></i><i></i><i></i></div>
  </div>
 </section>

 <section class="soft">
  <div class="wrap">
   <p class="kicker">What we do</p>
   <h2>Three services. Done well.</h2>
   <div class="grid">
    <div class="cell"><p class="num">01</p><h3>Replacement</h3><p>Swap drafty or worn windows for units sized to your home.</p></div>
    <div class="cell"><p class="num">02</p><h3>New installation</h3><p>Windows for additions, remodels and new construction.</p></div>
    <div class="cell"><p class="num">03</p><h3>Repair</h3><p>Broken glass, failed seals, stuck sashes and damaged screens.</p></div>
   </div>
  </div>
 </section>

 <section class="band">
  <div class="wrap">
   <h2>Drafty, foggy or broken?</h2>
   <p class="lead">Tell us what is going on and we will follow up to schedule a visit.</p>
   <div class="actions"><a class="btn" href="#work-order">Start a work order</a></div>
  </div>
 </section>
</div>

<!-- ============ SOCIAL ============ -->
<div class="page" id="social">
 <section>
  <div class="wrap">
   <p class="kicker">Social</p>
   <h2>Follow our work</h2>
   <p class="lead">Recent jobs, seasonal tips and offers.</p>
   <div class="actions">
    <a class="btn" data-link="instagram" target="_blank" rel="noopener">Instagram</a>
    <a class="btn alt" data-link="facebook" target="_blank" rel="noopener">Facebook</a>
    <button class="btn alt" id="share" type="button">Share this site</button>
   </div>

   <div class="posts">
    <article class="post">
     <div class="art">Feel a draft?</div>
     <p>Cold spot by the window? It may be time for a repair or replacement. Request a visit on our website. #windows #homeimprovement</p>
     <button type="button" class="copy">Copy caption</button>
    </article>
    <article class="post">
     <div class="art b">Before.<br>After.</div>
     <p>New windows, new view. Swipe to see this [neighborhood] project. #beforeandafter #windowreplacement</p>
     <button type="button" class="copy">Copy caption</button>
    </article>
    <article class="post">
     <div class="art c">Foggy glass?</div>
     <p>Moisture between the panes usually means a failed seal. Send us a work order and we will take a look. #windowrepair</p>
     <button type="button" class="copy">Copy caption</button>
    </article>
   </div>
   <p style="margin-top:28px"><a href="#studio">Make your own post graphic</a></p>
  </div>
 </section>
</div>

<!-- ============ POST STUDIO (for your team) ============ -->
<div class="page" id="studio">
 <section class="soft">
  <div class="wrap split">
   <div>
    <p class="kicker">Post studio</p>
    <h2>Make a graphic</h2>
    <div class="fields" style="grid-template-columns:1fr;margin-top:24px">
     <label>Headline<input id="s-head" value="Feel a draft?" maxlength="60"></label>
     <label>Second line<input id="s-sub" value="Book a window check today" maxlength="70"></label>
     <label>Size<select id="s-size">
      <option value="1080x1080">Square post (1080 × 1080)</option>
      <option value="1080x1350">Portrait post (1080 × 1350)</option>
      <option value="1080x1920">Story (1080 × 1920)</option>
     </select></label>
     <label>Style<select id="s-style">
      <option value="#111820,#ffffff">Dark</option>
      <option value="#1446a0,#ffffff">Blue</option>
      <option value="#ffffff,#111820">White</option>
     </select></label>
     <label>Background photo (optional)<input type="file" id="s-photo" accept="image/*"></label>
     <button class="btn" type="button" id="s-download">Download PNG</button>
    </div>
   </div>
   <canvas id="s-canvas" aria-label="Preview of your post graphic"></canvas>
  </div>
 </section>
</div>

<!-- ============ WORK ORDER ============ -->
<div class="page" id="work-order">
 <section class="soft">
  <div class="wrap" style="max-width:820px">
   <p class="kicker">Work order</p>
   <h2>Tell us about the job</h2>
   <p class="lead">Fields marked * are required.</p>
   <form id="order">
    <label>Name *<input name="Name" required autocomplete="name"></label>
    <label>Phone *<input name="Phone" type="tel" required autocomplete="tel"></label>
    <label>Email *<input name="Email" type="email" required autocomplete="email"></label>
    <label>Job address *<input name="Address" required autocomplete="street-address"></label>
    <label>Service *<select name="Service" required>
     <option value="">Choose one</option><option>Replacement</option><option>New installation</option><option>Repair</option><option>Not sure</option>
    </select></label>
    <label>Number of windows<input name="Windows" type="number" min="1" max="200"></label>
    <label>Preferred date<input name="Preferred date" type="date" id="date"></label>
    <label>Urgency<select name="Urgency"><option>Flexible</option><option>Within 2 weeks</option><option>Urgent: broken or unsecured</option></select></label>
    <label class="full">Window dimensions (width × height, in inches)<textarea name="Window dimensions" rows="3" placeholder="Example: Kitchen 36 × 48, Bedroom 30 × 60. Estimates are fine."></textarea></label>
    <label class="full">Describe the problem or project<textarea name="Details" rows="5"></textarea></label>
    <label class="full">Pictures of your windows<input type="file" id="photos" name="Photos" accept="image/*" multiple></label>
    <div class="full" id="thumbs" aria-live="polite"></div>
    <div class="full"><button class="btn" type="submit">Submit work order</button></div>
   </form>
   <div id="result" role="status" hidden></div>
  </div>
 </section>
</div>

</main>

<footer>
 <div class="wrap">
  <div>
   <strong data-c="name">Pane View Windows</strong><br>
   Serving <span data-c="area">Your City</span>
  </div>
  <div>
   <span data-c="phone">(000) 000-0000</span><br>
   <span data-c="email">hello@example.com</span>
  </div>
  <div>
   <a data-link="instagram" target="_blank" rel="noopener">Instagram</a>
   <a data-link="facebook" target="_blank" rel="noopener">Facebook</a>
  </div>
 </div>
</footer>

<script>
/* ========= SETTINGS: edit these ========= */
const SETTINGS = {
  name: "Pane View Windows",
  area: "Your City",
  phone: "(000) 000-0000",
  email: "hello@example.com",
  instagram: "https://www.instagram.com/",
  facebook: "https://www.facebook.com/",
  // Paste the address from a form service to receive work orders automatically.
  // Leave "" to have customers send the order from their own email app.
  formEndpoint: ""
};
/* ======================================== */

const $ = s => document.querySelector(s);
const $$ = s => document.querySelectorAll(s);

$$("[data-c]").forEach(el => el.textContent = SETTINGS[el.dataset.c]);
$$("[data-link]").forEach(a => a.href = SETTINGS[a.dataset.link]);
document.title = SETTINGS.name + " | Windows, installed right";

/* Highlight the menu link for the section on screen, and show scroll progress */
const links = [...$$("nav a")];
function onScroll(){
  const mark = innerHeight * .35;
  const max = document.documentElement.scrollHeight - innerHeight;
  let current = links[0];
  links.forEach(a => { if ($(a.hash).getBoundingClientRect().top <= mark) current = a; });
  if (max - scrollY < 4) current = links.at(-1);
  links.forEach(a => a === current ? a.setAttribute("aria-current","true") : a.removeAttribute("aria-current"));
  $("#progress").style.transform = "scaleX(" + (max > 0 ? scrollY / max : 0) + ")";
}
addEventListener("scroll", onScroll, {passive:true});
addEventListener("resize", onScroll);

/* Fade and slide content in as it scrolls into view */
if ("IntersectionObserver" in window && !matchMedia("(prefers-reduced-motion: reduce)").matches) {
  const io = new IntersectionObserver(entries => entries.forEach(e => {
    if (e.isIntersecting) { e.target.classList.add("in"); io.unobserve(e.target); }
  }), {threshold:.12});
  $$("section .split > *, section .wrap:not(.split) > :not(.grid):not(.posts):not(#result), .cell, .post").forEach(el => {
    el.classList.add("reveal");
    el.style.transitionDelay = ([...el.parentNode.children].indexOf(el) % 3) * 110 + "ms";
    el.addEventListener("transitionend", function done(ev){
      if (ev.target !== el || ev.propertyName !== "opacity") return;
      el.classList.remove("reveal","in"); el.style.transitionDelay = "";
      el.removeEventListener("transitionend", done);
    });
    io.observe(el);
  });
}

/* Copy and share */
async function copy(text, button){
  const label = button.textContent;
  try { await navigator.clipboard.writeText(text); button.textContent = "Copied"; }
  catch { button.textContent = "Select the text to copy"; }
  setTimeout(() => button.textContent = label, 1800);
}
$$(".copy").forEach(b => b.onclick = () => copy(b.previousElementSibling.textContent, b));
$("#share").onclick = async e => {
  const url = location.href.split("#")[0];
  if (navigator.share) { try { await navigator.share({title: SETTINGS.name, url}); } catch {} }
  else copy(url, e.target);
};

/* Work orders */
const form = $("#order"), result = $("#result");
const now = new Date();
$("#date").min = new Date(now - now.getTimezoneOffset()*60000).toISOString().slice(0,10);
const photos = $("#photos"), thumbs = $("#thumbs");
function preview(){
  thumbs.querySelectorAll("img").forEach(i => URL.revokeObjectURL(i.src));
  thumbs.replaceChildren(...[...photos.files].map(f => {
    const img = document.createElement("img");
    img.src = URL.createObjectURL(f); img.alt = f.name;
    return img;
  }));
}
photos.onchange = preview;

function show(message, order){
  result.replaceChildren();
  const h = document.createElement("h3"); h.textContent = message; result.append(h);
  if (order) {
    const pre = document.createElement("pre"); pre.textContent = order;
    const send = document.createElement("a");
    send.className = "btn";
    send.textContent = "Open email to send";
    send.href = "mailto:" + SETTINGS.email + "?subject=" + encodeURIComponent("Work order request") + "&body=" + encodeURIComponent(order);
    const c = document.createElement("button");
    c.type = "button"; c.className = "btn alt"; c.textContent = "Copy order";
    c.style.marginLeft = "8px"; c.onclick = () => copy(order, c);
    result.append(pre, send, c);
    const files = [...photos.files];
    if (files.length) {
      const note = document.createElement("p");
      note.style.marginTop = "14px";
      note.textContent = "Pictures are not added to the email automatically. Attach " + files.length + " picture(s) before you send it to " + SETTINGS.email + ".";
      result.append(note);
      if (navigator.canShare && navigator.canShare({files})) {
        const sh = document.createElement("button");
        sh.type = "button"; sh.className = "btn alt"; sh.textContent = "Share order with pictures";
        sh.style.marginTop = "12px";
        sh.onclick = () => navigator.share({files, title:"Work order request", text:"Send to " + SETTINGS.email + "\n\n" + order}).catch(() => {});
        result.append(sh);
      }
    }
  }
  result.hidden = false;
  result.scrollIntoView({block:"nearest"});
}

form.onsubmit = async e => {
  e.preventDefault();
  const data = new FormData(form);
  const order = [...data].filter(([k,v]) => typeof v === "string" && v).map(([k,v]) => k + ": " + v).join("\n");
  if (!SETTINGS.formEndpoint) return show("Almost done. Your order is not sent until you email it.", order);
  const button = form.querySelector("[type=submit]");
  button.disabled = true;
  try {
    const res = await fetch(SETTINGS.formEndpoint, {method:"POST", body:data, headers:{Accept:"application/json"}});
    if (!res.ok) throw new Error();
    form.reset();
    preview();
    show("Thank you. Your work order was sent.");
  } catch {
    show("That did not send. Please email your order instead.", order);
  }
  button.disabled = false;
};

/* Post studio */
const canvas = $("#s-canvas"), ctx = canvas.getContext("2d");
let photo = null;

function wrapText(text, maxWidth){
  const lines = [""];
  for (const word of text.split(" ")) {
    const test = (lines.at(-1) + " " + word).trim();
    if (ctx.measureText(test).width > maxWidth && lines.at(-1)) lines.push(word);
    else lines[lines.length-1] = test;
  }
  return lines;
}

function draw(){
  const [w,h] = $("#s-size").value.split("x").map(Number);
  let [bg,fg] = $("#s-style").value.split(",");
  canvas.width = w; canvas.height = h;
  ctx.fillStyle = bg; ctx.fillRect(0,0,w,h);
  if (photo) {
    const k = Math.max(w/photo.width, h/photo.height);
    ctx.drawImage(photo, (w-photo.width*k)/2, (h-photo.height*k)/2, photo.width*k, photo.height*k);
    ctx.fillStyle = "rgba(0,0,0,.5)"; ctx.fillRect(0,0,w,h);
    fg = "#ffffff";
  }
  ctx.strokeStyle = fg; ctx.lineWidth = 6; ctx.strokeRect(48,48,w-96,h-96);
  ctx.fillStyle = fg;
  const font = (weight,size) => ctx.font = weight + " " + size + "px system-ui, sans-serif";
  const fit = (text,x,y) => ctx.fillText(text, x, y, w-200);

  font(700,36); fit(SETTINGS.name.toUpperCase(), 100, 150);
  font(400,44);
  const sub = wrapText($("#s-sub").value, w-200);
  let y = h - 190 - (sub.length-1)*56;
  const subTop = y;
  sub.forEach(line => { fit(line,100,y); y += 56; });
  font(800,130);
  const head = wrapText($("#s-head").value, w-200);
  y = subTop - 110 - (head.length-1)*136;
  head.forEach(line => { fit(line,100,y); y += 136; });
  font(600,34); fit(SETTINGS.phone, 100, h-100);
}

["#s-head","#s-sub","#s-size","#s-style"].forEach(s => $(s).addEventListener("input", draw));
$("#s-photo").onchange = e => {
  const file = e.target.files[0];
  if (!file) { photo = null; return draw(); }
  const img = new Image();
  img.onload = () => { photo = img; draw(); URL.revokeObjectURL(img.src); };
  img.src = URL.createObjectURL(file);
};
$("#s-download").onclick = () => canvas.toBlob(blob => {
  const a = document.createElement("a");
  a.href = URL.createObjectURL(blob);
  a.download = "window-post.png";
  a.click();
  setTimeout(() => URL.revokeObjectURL(a.href), 1000);
});

draw();
onScroll();
</script>
</body>
</html>
