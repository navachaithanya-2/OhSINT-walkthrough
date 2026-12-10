# TryHackMe: OhSINT Walkthrough

> *"What information can you possibly get with just one image file?"*  
> More than you'd think. This write-up follows one JPEG all the way to a person's home city, email, holiday plans and password, using nothing but public information.

| | |
|---|---|
| **Platform** | [TryHackMe](https://tryhackme.com) |
| **Room** | OhSINT |
| **Category** | OSINT (Open-Source Intelligence) |
| **Difficulty** | Easy |
| **Tools used** | `exifTool`, `strings`, Search Engine, GitHub, WordPress blog, WiGLE.net |
| **Attack box** | Kali Linux |

> ⚠️ **Spoiler warning:** this page contains every answer for the room. Try it yourself first, then come back and compare notes.

---

## Table of contents

1. [What is OSINT?](#1-what-is-osint)
2. [Tools used](#2-tools-used)
3. [The walkthrough](#3-the-walkthrough)
4. [All answers at a glance](#4-all-answers-at-a-glance)
5. [Lessons learned](#5-lessons-learned)
6. [Quick command cheatsheet](#6-quick-command-cheatsheet)

---

## 1. What is OSINT?

**OSINT (Open-Source Intelligence)** is the practice of collecting and analysing information that is **publicly available**: websites, social media, code repositories, public databases, image metadata, and so on. No hacking into anything, no passwords guessed against a login page. It is simply *finding what people have already left lying around*.

OSINT is used by:

- **Red teamers and pentesters** for reconnaissance before an engagement (finding employee emails, technologies, exposed assets).
- **Blue teams and threat hunters** to see what an attacker could learn about their organisation.
- **Investigators and journalists** to verify images, locations and identities.
- **CTF players**, like in this room.

A simple way to think about it: every OSINT investigation is a loop of **find a clue, extract an identifier (name, username, email, location), pivot to a new source with it, repeat**. This room is a perfect small example of that loop.

---

## 2. Tools used

| Tool | What it does | Why we need it here |
|---|---|---|
| **`exifTool`** | Reads (and writes) metadata hidden inside files: camera model, GPS, author, copyright, software, timestamps. | The task file is a plain image, but its metadata contains the first lead. |
| **`strings`** | Prints human-readable text found inside a binary file. | A quick check for anything hidden in the raw bytes of the image. |
| **Search engine** | Finding every public page that mentions a username. | Pivoting from one name to the person's other accounts. |
| **GitHub** | Public profiles and READMEs often leak location, email and personal links. | Gave the city, email address and blog link. |
| **WiGLE.net** | A crowd-sourced database of Wi-Fi networks mapped by **BSSID** and location. | Turns a BSSID (MAC address of an access point) into an SSID and a map position. |
| **Browser (select-all / view-source)** | Reveals text hidden by styling, such as white text on a white background. | The password was hidden in plain sight on the blog. |

### SSID vs BSSID (important for this room)

- **SSID**: the *name* of a Wi-Fi network, the one you see in your phone's Wi-Fi list (e.g. `HomeWiFi`).
- **BSSID**: the *hardware (MAC) address* of the access point broadcasting that network, in the form `B4:5D:50:AA:86:41`.

The room asks for the **SSID**, but the target only leaks the **BSSID**. WiGLE bridges that gap, because wardrivers have already logged the BSSID together with its SSID and location.

---

## 3. The walkthrough

### Step 0: Get the task file

On the room page, download the task file (it is also on the AttackBox at `/Rooms/OhSINT`). It is just an image, a Windows XP style wallpaper named `WindowsXP_1551719014755.jpg`.

![The task file: WindowsXP_1551719014755.jpg](images/00-task-file.jpg)

Looks harmless, so the question is *what is hiding behind it?*

---

### Step 1: Check the file's metadata with ExifTool

Whenever I get an image in a CTF or an investigation, the first thing I do is look at its metadata.

```bash
cd Downloads
exiftool WindowsXP_1551719014755.jpg
```

![ExifTool output showing GPS coordinates and the Copyright field](images/01-exiftool-output.png)

Two things stand out:

- **Copyright: `OWoodflint`** → this looks like a username. This is our first real lead.
- **GPS Position: `54°17'41.27" N, 2°15'1.33" W`** → coordinates are embedded in the image.

> 💡 **Note:** these coordinates point to a rural area of northern England, which is **not** where the person lives (we confirm the real city later from his GitHub). Metadata is a clue, not the truth, so always verify it against a second source.

I also ran `strings` on the file to see if anything was hidden in the raw bytes:

```bash
strings WindowsXP_1551719014755.jpg
```

It returned nothing useful, so the metadata was the way forward.

---

### Step 2: Search the username

Now that we have the name `OWoodflint`, we search for it in the browser.

![Google results for owoodflint showing an X (Twitter) profile and a GitHub repository](images/02-google-search.png)

The results lead to two accounts that belong to the same person:

1. An **X (Twitter)** profile `@OWoodflint`
2. A **GitHub** account `OWoodfl1nt` (note the `1` instead of `i`, so watch out for look-alike characters)

---

### Step 3: The X (Twitter) profile

> **Q: What is this user's avatar of?**

Opening the X profile, the profile picture is a **cat** (you can already see the thumbnail in the search result above).

✅ **Answer: `cat`**

While reading his recent posts, one of them shares the **BSSID of his home network**: `B4:5D:50:AA:86:41`. That is exactly the kind of accidental leak OSINT feeds on.

---

### Step 4: Turn the BSSID into an SSID with WiGLE

> **Q: What is the SSID of the WAP he connected to?**

The question asks for an **SSID**, but the tweet gave a **BSSID**. I searched how the two relate, which led me to **[wigle.net](https://wigle.net)**, a database of Wi-Fi networks collected by people driving and walking around with scanners.

How I used it:

1. Create a free account on wigle.net and log in.
2. Open the **Advanced Search / Map** view.
3. Paste the BSSID into the **BSSID** field and run the search.
4. The map jumps to the place where that access point was recorded, **London**. Zoom in on the marker and the network's **SSID** is listed.

![WiGLE map with the BSSID entered, showing a marker over London](images/04-wigle-map.png)

✅ **Answer (SSID): `UnileverWiFi`**

---

### Step 5: The GitHub profile

> **Q: What city is this person in?**  
> **Q: What is his personal email address?**  
> **Q: What site did you find his email address on?**

Back to the second account, the GitHub repository `people_finder`. Its README gives away a lot:

![GitHub README of OWoodfl1nt/people_finder](images/03-github-readme.png)

From the README:

- *"Hi all, I am from **London**..."* → the city
- *"Email me if you want to help out: **OWoodflint@gmail.com**"* → the email address
- A link to his personal WordPress blog: `https://oliverwoodflint.wordpress.com/`

✅ **City: `London`** (it also matches the WiGLE result)  
✅ **Email: `OWoodflint@gmail.com`**  
✅ **Site where the email was found: `Github`**

---

### Step 6: The blog (holiday location)

> **Q: Where has he gone on holiday?**

Following the link from GitHub takes us to his blog.

![Oliver Woodflint blog post saying he is in New York](images/05-blog-new-york.png)

The only post says: *"Im in New York right now, so I will update this site right away with new photos!"*

✅ **Answer: `New York`**

---

### Step 7: The hidden password

> **Q: What is the person's password?**

Looking closely at the blog post, there is a suspicious **empty gap** between the text and the post footer. Something is occupying that space. The text is styled **white on a white background**, so you cannot see it normally.

Ways to reveal it:

- Press **Ctrl + A** (select all) and the hidden text gets highlighted.
- Right-click → **View Page Source** (or `Ctrl + U`) and search the post body.
- Inspect Element and check for text colour matching the background.

![Hidden white text revealed after selecting it on the blog page](images/06-blog-hidden-password.png)

✅ **Answer: `pennYDr0pper.!`**

---

### Step 8: Room complete 🎉

With all six answers submitted, the room shows **100% complete**.

![TryHackMe OhSINT room completed 100%](images/07-room-completed.png)

---

## 4. All answers at a glance

| # | Question | Answer | Where it came from |
|---|---|---|---|
| 1 | What is this user's avatar of? | `cat` | X (Twitter) profile |
| 2 | What city is this person in? | `London` | GitHub README (confirmed by WiGLE) |
| 3 | What is the SSID of the WAP he connected to? | `UnileverWiFi` | WiGLE lookup of the BSSID from his tweet |
| 4 | What is his personal email address? | `OWoodflint@gmail.com` | GitHub README |
| 5 | What site did you find his email address on? | `Github` | - |
| 6 | Where has he gone on holiday? | `New York` | WordPress blog post |
| 7 | What is the person's password? | `pennYDr0pper.!` | Hidden white text on the blog |

### The investigation chain

```
JPEG file ──ExifTool──▶ Copyright: OWoodflint
      └─▶ username search ──▶ X profile ──▶ avatar (cat) + BSSID in a tweet
                       │                         └─▶ WiGLE ──▶ SSID + London
                       └──▶ GitHub ──▶ city, email, blog link
                                          └─▶ Blog ──▶ New York + hidden password
```

---

## 5. Lessons learned

### As an investigator
- **Always check metadata first.** One field (`Copyright`) unlocked the entire room.
- **Pivot on every identifier.** Username → profile → email → blog, with each source giving something for the next.
- **Cross-check your findings.** The GPS data in the image didn't match the real city, while GitHub and WiGLE both agreed on London.
- **Read pages closely.** Odd spacing and white text hid the most valuable answer.
- **New tool learned:** WiGLE was new to me, and now I know how a BSSID can be mapped back to a network name and a location.

### As a defender (how this person could have protected himself)
- Strip metadata (EXIF) from photos before publishing them.
- Don't reuse the same username across platforms.
- Never post router/BSSID screenshots or details of your home network.
- Don't announce where you are on holiday in real time.
- Never store passwords on a web page, even "hidden" ones. Hiding is not security.

---

## 6. Quick command cheatsheet

```bash
# Metadata
exiftool image.jpg                 # all metadata
exiftool -gps:all image.jpg        # only GPS tags
exiftool -Copyright -Artist image.jpg

# Raw strings
strings image.jpg | less
strings -n 8 image.jpg | grep -i password
```

Useful sites: [wigle.net](https://wigle.net) · [GitHub](https://github.com) · [OSINT Framework](https://osintframework.com)

---

*Written by **NAVACHAITHANYA** · December 2026 · Part of my hands-on cybersecurity learning journey.*  
*This room uses a fictional persona created by TryHackMe for educational purposes. Only practise OSINT on targets you are authorised to investigate.*
