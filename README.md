from pathlib import Path
import zipfile, textwrap

root = Path("/mnt/data/udula_techverse_website")
root.mkdir(exist_ok=True)

html = r'''<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Udula Techverse — explore technology, computer tips, Windows tutorials and Arduino robotics.">
  <title>UDULA TECHVERSE | Explore Technology</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header class="site-header">
    <a class="brand" href="#home"><span class="brand-mark">UT</span><span>UDULA <b>TECHVERSE</b></span></a>
    <nav aria-label="Main navigation">
      <a href="#home">Home</a><a href="#about">About</a><a href="#topics">Explore</a><a href="#projects">Projects</a><a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="hero-grid"></div>
      <div class="hero-copy">
        <p class="eyebrow">TECHNOLOGY · INNOVATION · KNOWLEDGE</p>
        <h1>UDULA<br><span>TECHVERSE</span></h1>
        <p class="tagline">Explore The World Of Technology</p>
        <p class="hero-text">Discover useful computer tips, learn about Windows, and explore creative Arduino and robotics projects.</p>
        <a class="button" href="#topics">Explore Now <span>↗</span></a>
      </div>
      <div class="orbit-art" aria-hidden="true">
        <div class="orbit orbit-one"></div><div class="orbit orbit-two"></div>
        <div class="core"><span>UT</span><small>FUTURE TECH</small></div>
        <i class="spark s1"></i><i class="spark s2"></i><i class="spark s3"></i>
      </div>
      <div class="hero-bottom">LEARN <i>•</i> CREATE <i>•</i> INNOVATE</div>
    </section>

    <section class="intro section" id="about">
      <div class="section-label">01 / ABOUT</div>
      <div>
        <p class="eyebrow">WELCOME TO MY DIGITAL WORLD</p>
        <h2>Hi, I'm <span>Udula Manujaya.</span></h2>
        <p class="body-copy">Welcome to Udula Techverse! This is a place to explore technology, discover helpful computer tips, learn Windows tutorials, and see exciting Arduino and robotics projects. Let's learn something new and build a brighter digital future.</p>
        <p class="motto">Learn <i>•</i> Innovate <i>•</i> Grow</p>
      </div>
      <div class="about-card"><div class="avatar">UT</div><strong>UDULA TECHVERSE</strong><small>TECH ENTHUSIAST · CREATOR</small></div>
    </section>

    <section class="section topics" id="topics">
      <div class="section-label">02 / EXPLORE</div>
      <p class="eyebrow">WHAT YOU CAN DISCOVER</p>
      <h2>Explore <span>Our Topics</span></h2>
      <div class="cards">
        <article class="topic-card"><div class="card-icon">⌘</div><h3>Computer Tips</h3><p>Helpful tips, useful software and simple ways to understand computers.</p><a href="#contact">Explore topic ↗</a></article>
        <article class="topic-card"><div class="card-icon">⚙</div><h3>Arduino & Robotics</h3><p>Discover beginner-friendly electronics, sensors and creative robot projects.</p><a href="#projects">View projects ↗</a></article>
        <article class="topic-card"><div class="card-icon">▦</div><h3>Windows Tutorials</h3><p>Learn Windows features, settings and practical computer skills.</p><a href="#contact">Explore topic ↗</a></article>
        <article class="topic-card"><div class="card-icon">◈</div><h3>Technology News</h3><p>Keep learning about new ideas, digital tools and technology trends.</p><a href="#contact">Explore topic ↗</a></article>
      </div>
    </section>

    <section class="project-band section" id="projects">
      <div><p class="eyebrow">03 / MAKE SOMETHING</p><h2>Ideas become <span>projects.</span></h2><p class="body-copy">From smart-home experiments to robotics, every project is a chance to learn by creating.</p></div>
      <div class="project-graphic"><span class="chip">⌬</span><span class="circuit-line"></span><small>BUILD · TEST · IMPROVE</small></div>
    </section>

    <section class="contact section" id="contact">
      <div class="section-label">04 / CONNECT</div>
      <p class="eyebrow">LET'S STAY CONNECTED</p>
      <h2>Keep exploring. <span>Keep learning.</span></h2>
      <p class="body-copy">Have a technology topic or project idea? Connect through my channel and follow future updates.</p>
      <a class="button" href="https://www.youtube.com/" target="_blank" rel="noopener">Visit YouTube <span>↗</span></a>
      <p class="small-note">Replace this YouTube link with your own channel address when ready.</p>
    </section>
  </main>

  <footer><a class="brand" href="#home"><span class="brand-mark">UT</span><span>UDULA <b>TECHVERSE</b></span></a><p>Dream Big. Build the Future.</p><small>© 2026 Udula Techverse. All rights reserved.</small></footer>
</body>
</html>
'''

css = r'''@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');
:root{--bg:#050b16;--panel:#0a1629;--blue:#00bfff;--cyan:#25e2f2;--white:#f4f8ff;--muted:#9db0c9;--line:rgba(0,191,255,.25)}
*{box-sizing:border-box}html{scroll-behavior:smooth}body{margin:0;background:var(--bg);color:var(--white);font-family:Inter,Arial,sans-serif;line-height:1.6}a{color:inherit;text-decoration:none}.site-header{height:auto;min-height:76px;padding:14px 6%;display:flex;align-items:center;justify-content:space-between;gap:24px;background:rgba(3,9,19,.95);border-bottom:1px solid var(--line);position:sticky;top:0;z-index:5;backdrop-filter:blur(12px)}.brand{display:flex;align-items:center;gap:12px;font-weight:900;letter-spacing:.04em;white-space:nowrap}.brand b{color:var(--cyan)}.brand-mark{width:42px;height:42px;border:2px solid var(--blue);border-radius:13px;display:grid;place-items:center;color:var(--cyan);font-weight:900;box-shadow:0 0 20px #00bfff55}nav{display:flex;gap:25px;flex-wrap:wrap;font-size:.88rem;color:#c5d4e7}nav a:hover{color:var(--cyan)}.hero{min-height:590px;padding:95px 8% 50px;position:relative;overflow:hidden;background:radial-gradient(ellipse at 80% 40%,#063e69 0,#071a34 28%,#050b16 68%)}.hero-grid{position:absolute;inset:0;opacity:.18;background-image:linear-gradient(rgba(0,191,255,.2) 1px,transparent 1px),linear-gradient(90deg,rgba(0,191,255,.2) 1px,transparent 1px);background-size:45px 45px;mask-image:linear-gradient(90deg,transparent,#000)}.hero-copy{position:relative;z-index:1;max-width:670px}.eyebrow{color:var(--cyan);font-size:.75rem;font-weight:800;letter-spacing:.2em}.hero h1{font-size:clamp(3.6rem,9vw,7.5rem);line-height:.9;letter-spacing:-.07em;margin:20px 0}.hero h1 span{color:var(--blue);text-shadow:0 0 28px #00bfff66}.tagline{font-size:clamp(1.2rem,2.5vw,1.8rem);font-weight:700;margin:24px 0 10px}.hero-text,.body-copy{color:var(--muted);max-width:620px}.button{display:inline-flex;gap:24px;align-items:center;padding:13px 22px;margin-top:18px;border-radius:7px;background:linear-gradient(110deg,#0077df,#00c9e8);font-weight:800;box-shadow:0 8px 28px #008ee544}.button:hover{filter:brightness(1.15);transform:translateY(-2px)}.orbit-art{position:absolute;width:380px;height:380px;right:9%;top:105px;border-radius:50%;display:grid;place-items:center}.orbit{position:absolute;border:1px solid #00bfff66;border-radius:50%;transform:rotate(-25deg)}.orbit-one{width:100%;height:55%}.orbit-two{width:78%;height:100%;transform:rotate(55deg)}.core{width:175px;height:175px;border-radius:50%;display:flex;flex-direction:column;align-items:center;justify-content:center;background:radial-gradient(circle at 35% 25%,#145b8d,#061426 68%);border:2px solid var(--blue);box-shadow:0 0 55px #00aaff77,inset 0 0 30px #00aaff44}.core span{font-size:4rem;font-weight:900;color:var(--cyan);letter-spacing:-.1em}.core small,.project-graphic small{font-size:.62rem;letter-spacing:.2em;color:var(--muted)}.spark{position:absolute;width:9px;height:9px;border-radius:50%;background:var(--cyan);box-shadow:0 0 20px var(--cyan)}.s1{top:22%;left:18%}.s2{right:8%;top:48%}.s3{bottom:12%;left:55%}.hero-bottom{position:relative;margin-top:70px;color:#d7e8f8;letter-spacing:.3em;font-size:.78rem}.hero-bottom i,.motto i{color:var(--cyan);font-style:normal;padding:0 10px}.section{padding:85px 8%;border-top:1px solid var(--line)}.section-label{font-size:.7rem;color:#63809f;letter-spacing:.18em;margin-bottom:28px}.section h2{font-size:clamp(2rem,4vw,3.2rem);line-height:1.1;margin:10px 0 20px}.section h2 span{color:var(--cyan)}.intro{display:grid;grid-template-columns:150px 1fr 220px;gap:30px;align-items:center}.motto{color:var(--cyan);font-weight:800;letter-spacing:.08em}.about-card{border:1px solid var(--line);border-radius:14px;padding:25px 15px;text-align:center;background:linear-gradient(145deg,#102442,#07101e)}.avatar{width:90px;height:90px;margin:0 auto 15px;border-radius:25px;display:grid;place-items:center;font-size:2.4rem;font-weight:900;color:var(--cyan);background:linear-gradient(135deg,#073b70,#07101e);border:1px solid var(--blue);box-shadow:0 0 25px #00aaff33}.about-card strong,.about-card small{display:block}.about-card small{color:var(--muted);font-size:.62rem;letter-spacing:.12em;margin-top:5px}.topics{background:#07101e}.cards{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-top:35px}.topic-card{padding:25px 22px;border:1px solid var(--line);border-radius:12px;background:linear-gradient(155deg,#10213a,#080f1c);transition:.2s}.topic-card:hover{transform:translateY(-5px);border-color:var(--blue);box-shadow:0 12px 35px #008cff22}.card-icon{font-size:2.5rem;color:var(--cyan);text-shadow:0 0 20px #00bfff88}.topic-card h3{margin:12px 0 6px}.topic-card p{color:var(--muted);font-size:.9rem;min-height:85px}.topic-card a{color:var(--cyan);font-weight:700;font-size:.85rem}.project-band{display:grid;grid-template-columns:1fr 1fr;gap:40px;align-items:center;background:radial-gradient(ellipse at 80% 50%,#07365b,#050b16 65%)}.project-graphic{min-height:210px;border:1px solid var(--line);border-radius:15px;display:flex;align-items:center;justify-content:center;flex-direction:column;gap:15px;background:repeating-linear-gradient(135deg,transparent 0 18px,#00bfff0a 18px 19px)}.chip{font-size:5rem;color:var(--cyan);text-shadow:0 0 35px #00bfff}.circuit-line{width:65%;height:2px;background:linear-gradient(90deg,transparent,var(--blue),transparent)}.contact{text-align:center}.contact .body-copy{margin:0 auto}.small-note{font-size:.75rem;color:#71849b}footer{padding:35px 8%;display:flex;align-items:center;justify-content:space-between;gap:20px;flex-wrap:wrap;background:#030811;border-top:1px solid var(--line)}footer p{color:var(--cyan);font-weight:700}footer small{color:#71849b}
@media(max-width:900px){.orbit-art{right:-100px;opacity:.45}.hero-copy{max-width:620px}.intro{grid-template-columns:1fr 180px}.intro .section-label{grid-column:1/-1}.cards{grid-template-columns:repeat(2,1fr)}}@media(max-width:620px){.site-header{align-items:flex-start;flex-direction:column}.site-header nav{gap:12px;font-size:.8rem}.hero{padding:75px 7% 35px;min-height:560px}.orbit-art{width:260px;height:260px;right:-115px;top:210px;opacity:.3}.core{width:120px;height:120px}.core span{font-size:3rem}.hero-bottom{font-size:.62rem;letter-spacing:.15em}.section{padding:60px 7%}.intro,.project-band{grid-template-columns:1fr}.about-card{max-width:240px}.cards{grid-template-columns:1fr}.topic-card p{min-height:0}footer{align-items:flex-start;flex-direction:column}}
'''

readme = """UDULA TECHVERSE — Website files

1. Extract this ZIP file.
2. Open https://github.com and sign in.
3. Create a NEW PUBLIC repository named: udula-techverse
4. Click Add file > Upload files.
5. Upload index.html and style.css (and this README if you want).
6. Click Commit changes.
7. Open repository Settings > Pages.
8. Under Build and deployment, choose Deploy from a branch.
9. Choose branch main and folder /(root), then Save.
10. Wait for the deployment, then open the URL shown in Settings > Pages.

Note: GitHub Pages sites are public. Do not upload passwords, home address, phone number, private photos, or other private information.
"""

(root / "index.html").write_text(html, encoding="utf-8")
(root / "style.css").write_text(css, encoding="utf-8")
(root / "README.txt").write_text(readme, encoding="utf-8")

zip_path = Path("/mnt/data/udula_techverse_website.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.iterdir():
        z.write(p, arcname=p.name)

print(f"Created: {zip_path}")
print("Included:", ", ".join(p.name for p in root.iterdir()))

