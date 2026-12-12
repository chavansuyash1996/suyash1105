# Suyash Chavan portfolio: index.html

A one-file portfolio site. Everything is inside `index.html`: the home page, six case studies, the images, four short videos, a patent window and the downloadable resume. There is nothing to install and no build step.

## Contents

1. [Quick start](#quick-start)
2. [What is on the page](#what-is-on-the-page)
3. [Case studies and links](#case-studies-and-links)
4. [Password protection](#password-protection)
5. [Change the password or edit a protected case study](#change-the-password-or-edit-a-protected-case-study)
6. [Replace the resume](#replace-the-resume)
7. [Edit the Recognition section](#edit-the-recognition-section)
8. [Edit the rest of the page](#edit-the-rest-of-the-page)
9. [Hosting](#hosting)
10. [Privacy and performance](#privacy-and-performance)
11. [Browser support](#browser-support)
12. [Known limits](#known-limits)
13. [File map](#file-map)

## Quick start

- **Open it locally:** double-click `index.html`. It works from a folder on your computer.
- **Host it:** upload `index.html` to any static host (Vercel, Netlify, GitHub Pages, S3). Keep the name `index.html`. No other file is needed.
- **Size:** about 10.8 MB. Most of that is images and video, plus the five Slack screenshots in Recognition. A host that serves gzip or Brotli will send less.

## What is on the page

The home page runs in this order. The top navigation follows the same order.

| Order | Section | Anchor | Nav link |
|---|---|---|---|
| 1 | Hero: photo, three info cards, "See my work" and the "Something interesting is coming" button | `#hero` | |
| 2 | Highlights: five result cards | `#highlights` | Highlights |
| 3 | Statement: the paragraph that lights up word by word as you scroll | `#statement` | |
| 4 | AI in the workflow: before and now, with PMs, XDs and PDs | `#ai` | AI |
| 5 | How I work: five phases with an animated example | `#process` | Process |
| 6 | Selected work: six case study cards | `#work` | Work |
| 7 | Beyond the screen: three industrial design concepts | `#beyond` | |
| 8 | Recognition: three leadership quotes and three launch posts, with the original Slack posts | `#recognition` | Recognition |
| 9 | Coming soon | `#soon` | |
| 10 | What I bring: four cards | `#capabilities` | |
| 11 | About: experience, education, awards, certifications, skills, tools, resume download | `#about` | About |
| 12 | FAQ | `#faq` | FAQ |
| 13 | Get in touch: email and LinkedIn | `#contact` | Get in touch |

Other pieces:

- **Recognition popover.** The launch cards and the quote links open the original Slack post full size, with a slim details strip below it. Arrow keys move between the five posts and Escape closes it.
- **Patent window.** Opens from the hero card, the highlights card and the About section. It closes with the X, Escape, the Close button or a click outside it.
- **Download resume.** One link, in About. The PDF is embedded in the file (see [Replace the resume](#replace-the-resume)).
- Every home section is designed to fit one screen on a laptop. About, Selected work and Recognition are taller on purpose.

## Case studies and links

Each case study opens inside the same page, with the site header and the contact footer around it. Links use the full case study name, so the address bar shows the title.

| Case study | Link | Protected |
|---|---|---|
| Know what you've used. Buy more when you need it. (Omni credits) | `#know-what-you-ve-used-buy-more-when-you-need-it` | Yes |
| A safety net for every subscription (backup payment method) | `#a-safety-net-for-every-subscription` | Yes |
| Redefining fair UX with a one-step cancel experience | `#redefining-fair-ux-with-a-one-step-cancel-experience` | Yes |
| Building a cohesive mobile design system for JPMC | `#building-a-cohesive-mobile-design-system-for-jpmc` | Yes |
| A travel and expense platform for Cognizant | `#a-travel-and-expense-platform-for-cognizant` | No |
| Electrifying the road: MG Motor Comet EV | `#electrifying-the-road-mg-motor-comet-ev` | No |

- **Section links.** Add a dash and a section id to a case study link, for example `#a-safety-net-for-every-subscription-s4`. A protected case study asks for the password first, then scrolls to that section.
- **Old short links** such as `#case-te` and `#te-design` still work.
- **Side index.** A numbered list of sections appears on wide screens (from 1440 px for the open case studies and JPMC, from about 1580 to 1700 px for the others).
- **Tab titles** use the pattern `Case study title | Suyash Chavan`.

## Password protection

Four case studies are protected: Omni credits, the backup payment method, the cancel flow and JPMC.

**What a visitor sees**

1. They click "Read the case study" on a card marked "Password protected case study".
2. A project window opens with the role, the problem, "my move" and the proof, plus two buttons: "I know the password" and "Reach me on LinkedIn".
3. "I know the password" opens a small password window. A wrong password shows an error. The right one opens the case study.
4. When they leave the case study (back link, header link, browser back) it locks again. The next visit asks for the password again.

**How it works**

- Each protected case study (its HTML, CSS and script) is stored encrypted inside the file, in a `<script type="application/octet-stream" id="case-enc-...">` block.
- Encryption is AES-256-GCM. The key comes from the password with PBKDF2 (SHA-256, 200,000 rounds). The data is gzip-compressed before it is encrypted.
- The browser decrypts it with the Web Crypto API when the right password is entered. The decrypted case study is built into a shadow root and is removed again on leaving.
- The password is not stored in the file. Nothing is saved in cookies, localStorage or sessionStorage.
- The text of a protected case study cannot be found by viewing the source or searching the file. The cards and project windows on the home page are public, so what they say is visible to everyone.

**What it does not do**

- It is client-side protection. Someone can try passwords as fast as their computer allows, and there is no lockout. Use a long password if the content is sensitive.
- Once unlocked, the visitor can see and copy what is on screen.

## Change the password or edit a protected case study

The protected case studies are encrypted, so you cannot edit them as plain text. The script below unpacks them, lets you edit the files, and packs them again. It needs Python 3 and one package: `pip install cryptography`.

Save this as `protect.py` next to `index.html`:

```python
#!/usr/bin/env python3
"""protect.py: work with the protected case studies inside index.html.

  python protect.py extract index.html OLDPASSWORD folder   -> folder/<name>.html and folder/<name>.js
  python protect.py pack    index.html NEWPASSWORD folder   -> encrypts the files in folder back into index.html
  python protect.py passwd  index.html OLDPASSWORD NEWPASSWORD
"""
import base64, gzip, hashlib, json, os, re, sys
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

NAMES = ['omni', 'bp', 'qb', 'jpmc']   # omni credits, backup payment, cancel flow, JPMC
ROUNDS = 200000


def key(password, salt):
    return hashlib.pbkdf2_hmac('sha256', password.encode(), salt, ROUNDS, dklen=32)


def decrypt(blob, password):
    raw = base64.b64decode(blob.strip())
    salt, iv, data = raw[:16], raw[16:28], raw[28:]
    return json.loads(gzip.decompress(AESGCM(key(password, salt)).decrypt(iv, data, None)))


def encrypt(payload, password):
    salt, iv = os.urandom(16), os.urandom(12)
    data = gzip.compress(json.dumps(payload, ensure_ascii=False).encode('utf-8'), 9)
    return base64.b64encode(salt + iv + AESGCM(key(password, salt)).encrypt(iv, data, None)).decode()


def blob_pattern(name):
    return re.compile(r'(<script type="application/octet-stream" id=case-enc-%s>)([^<]*)(</script>)' % name)


def main():
    cmd, path = sys.argv[1], sys.argv[2]
    html = open(path, encoding='utf-8').read()
    if cmd == 'extract':
        password, folder = sys.argv[3], sys.argv[4]
        os.makedirs(folder, exist_ok=True)
        for n in NAMES:
            p = decrypt(blob_pattern(n).search(html).group(2), password)
            open(os.path.join(folder, n + '.html'), 'w', encoding='utf-8').write(p['h'])
            open(os.path.join(folder, n + '.js'), 'w', encoding='utf-8').write(p['j'])
        print('extracted', ', '.join(NAMES), 'to', folder)
    elif cmd in ('pack', 'passwd'):
        if cmd == 'pack':
            password, folder = sys.argv[3], sys.argv[4]
            payloads = {n: {'h': open(os.path.join(folder, n + '.html'), encoding='utf-8').read(),
                            'j': open(os.path.join(folder, n + '.js'), encoding='utf-8').read()} for n in NAMES}
        else:
            old, password = sys.argv[3], sys.argv[4]
            payloads = {n: decrypt(blob_pattern(n).search(html).group(2), old) for n in NAMES}
        for n in NAMES:
            m = blob_pattern(n).search(html)
            html = html[:m.start()] + m.group(1) + encrypt(payloads[n], password) + m.group(3) + html[m.end():]
        open(path, 'w', encoding='utf-8').write(html)
        print('packed', ', '.join(NAMES), 'into', path)
    else:
        sys.exit(__doc__)


main()
```

**Change the password only**

```
python protect.py passwd index.html OLDPASSWORD NEWPASSWORD
```

**Edit a protected case study**

```
python protect.py extract index.html PASSWORD work
# edit work/omni.html (the page) or work/omni.js (the behaviour), then:
python protect.py pack index.html PASSWORD work
```

Keep a copy of `index.html` before you run `pack` or `passwd`. All four case studies use the same password.

A protected case study is stored as the HTML page plus CSS in `<name>.html` and its script in `<name>.js`. The script defines a function named `initCase_<name>(R)`, where `R` is the shadow root. Keep that name, and use `R.querySelector` and `R.getElementById` instead of `document`.

## Replace the resume

The link in About has the id `resume-dl`. Its `href` holds the PDF as a base64 data link, so the resume travels inside the file.

```python
import base64, re
html = open('index.html', encoding='utf-8').read()
pdf = base64.b64encode(open('Suyash_Chavan_Resume.pdf', 'rb').read()).decode()
html = re.sub(r'(id=resume-dl download=Suyash_Chavan_Resume\.pdf href="data:application/pdf;base64,)[A-Za-z0-9+/=]+(")',
              lambda m: m.group(1) + pdf + m.group(2), html)
open('index.html', 'w', encoding='utf-8').write(html)
```

- The file name people get is `Suyash_Chavan_Resume.pdf`, set by the `download` attribute.
- The resume contains your phone number and email, and anyone can download it.
- A small script next to the link makes it work inside the Claude artifact preview, where plain download links are blocked. Hosted on its own, the link downloads directly.

## Edit the Recognition section

The section is plain HTML inside `<section id="recognition">`, between "Beyond the screen" and the dark teaser. It uses the page's own `.sec`, `.wrap`, `.eyebrow`, `.h2` and `.rv` classes, so the headings, spacing and reveal motion follow the rest of the site.

- **Quotes and launch cards.** Edit the text directly. The three quote cards are `.rec-q`, the three launch cards are `.rec-card`.
- **Popover details.** The title and the numbered rows in the popover come from a `DATA` object in the last `<script>` of the file. Each post (`note`, `congrats`, `adv`, `buy`, `backup`) has an eyebrow, a tag, a title, a date line and its rows. The row at position 2 is highlighted in blue. `ORDER` sets the order the arrow keys follow.
- **Replace a screenshot.** The three launch screenshots sit inside `<button data-shot="adv|buy|backup">`. The two quote screenshots sit in `<template id="rec-extra">` with `data-key="note|congrats"`. Each is a WebP data link, about 2,600 px wide. This snippet swaps one:

```python
import base64, io, re
from PIL import Image

KEY = 'adv'                       # adv, buy, backup, note or congrats
im = Image.open('new_screenshot.png').convert('RGB')
buf = io.BytesIO(); im.save(buf, 'WEBP', quality=84, method=6)
uri = 'data:image/webp;base64,' + base64.b64encode(buf.getvalue()).decode()

html = open('index.html', encoding='utf-8').read()
if KEY in ('note', 'congrats'):
    pat = r'(<img data-key="%s" src=")[^"]+(" )width="\d+" height="\d+"' % KEY
else:
    pat = r'(data-shot="%s"[^>]*><img src=")[^"]+(" )width="\d+" height="\d+"' % KEY
new = re.sub(pat, lambda m: m.group(1) + uri + m.group(2) + 'width="%d" height="%d"' % im.size, html, count=1)
assert new != html, 'image not found'
open('index.html', 'w', encoding='utf-8').write(new)
```

- **Remove a launch.** Delete its `<article class="rec-card">`. The popover would still list it, so also delete its key from `ORDER` and `DATA` in the last script.
- **Before you publish.** The screenshots show colleagues' names, handles and some internal figures. Hosting them publicly is your decision. If you change your mind, delete the three `.rec-card` articles and the two quote links, or move the section behind the password.

## Edit the rest of the page

The home page and the two open case studies (Travel and expense, MG Motor) are plain text inside `index.html`. Open the file in a code editor and search for the words you want to change.

- Text is plain HTML. Keep the tags around it.
- Use straight or curly quotes consistently with the rest of the page. The page uses curly apostrophes in visible text.
- Search for the exact visible sentence. It is usually in one piece, sometimes split by a tag such as `<b>`.
- After editing, open the file and click through the section you changed. A missing closing tag can break the layout below it.
- Do not edit the long `case-enc-...` blocks by hand. Use `protect.py` instead.

## Hosting

- **HTTPS is needed to unlock case studies.** The Web Crypto API only works on `https://`, on `localhost`, and on a file opened from disk. On plain `http://` a visitor will see "This browser can't unlock it here."
- **Compression.** Turn on gzip or Brotli on your host. The text compresses well. The images and video are already compressed.
- **Caching.** The file changes only when you edit it, so a normal cache setting is fine.
- **Claude preview.** If you publish the page as a Claude artifact, declare the `downloads` capability so the resume button can save the PDF.

## Privacy and performance

- No analytics, no tracking, no cookies and no local storage.
- No web fonts. The page uses the system font stack (SF Pro on Apple devices, Helvetica or Arial elsewhere).
- No network requests when the page loads. The only links that leave the page are your LinkedIn profile and your email address.
- Images are WebP, scaled to at most 1400 px wide. The four videos (one in Travel and expense, one in the JPMC hero, two in the cancel flow) are H.264 and play muted and looped.
- The page respects the "reduce motion" setting. Animations stop and the hero teaser pulse is removed.

## Browser support

Current Chrome, Edge, Safari 16.4 or later, and Firefox 113 or later. The password windows need `crypto.subtle` and `DecompressionStream`, which these versions have. Without them the home page and the two open case studies still work, and the protected ones show an error instead of opening.

## Known limits

- Protected content is encrypted in the file, but it is not server-side security (see [Password protection](#password-protection)).
- The page is one large file. Slow connections will wait for the whole thing before it works.
- The statement paragraph and some tab captions animate. If you edit them, check that the word-by-word light-up still reaches the end.

## File map

Useful ids and markers if you open the file in an editor.

| Marker | What it is |
|---|---|
| `<main id=top>` | Start of the home page |
| `id=view-home`, `id=view-case` | The two views. The page switches between them. |
| `id=case-host-omni`, `-bp`, `-qb`, `-jpmc`, `-mg`, `-te` | Empty containers where each case study is built when opened |
| `id=case-enc-omni`, `-bp`, `-qb`, `-jpmc` | The encrypted protected case studies |
| `id=case-tpl-mg`, `-te` | The two open case studies, stored as inert templates |
| `id=gate-omni`, `-bp`, `-qb`, `-jpmc` | The project windows shown before the password |
| `id=pw`, `#pw-input`, `#pw-go` | The shared password window |
| `id=patent` | The patent window |
| `id=recognition` | The Recognition section |
| `id=rec-dlg`, `id=rec-extra` | The Recognition popover, and the two stored quote screenshots it uses |
| `id=resume-dl` | The Download resume link, with the PDF inside |
| `id=process`, `#viewer`, `#viewer-tabs` | How I work and its animated example |
| `id=ai`, `#ai-tabs` | AI in the workflow |
