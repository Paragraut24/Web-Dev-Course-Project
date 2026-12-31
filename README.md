# 🏑 Department of Sports | खेल विभाग

**Web development course project** · HTML · CSS · JavaScript

Explore Indian sporting highlights, browse department announcements and walk through a sample grievance form. This student project recreates the experience of a public information portal using static pages and browser-side JavaScript.

> **Demo only** — This is an unofficial course project. It cannot file a grievance with the government. Use fictional details because the browser can include form values in the address bar and history.

## Kick off locally

```bash
git clone https://github.com/Paragraut24/Web-Dev-Course-Project.git
cd Web-Dev-Course-Project
python3 -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost:8000](http://localhost:8000/). Start the server inside the project folder so the **Grievance Form** link resolves from the site root. Some images and external resources need an internet connection.

## Tour the portal

| Stop | What to try |
| --- | --- |
| [Home](index.html) | Follow the five-slide sports gallery. It advances every five seconds, or you can use the arrows to move between highlights. |
| [Department of Sports](fy2.html) | Browse dated notices and recruitment announcements under **What is New**. |
| [Grievance Form](index2.html) | Try a nine-digit contact number to see the validation message. Then enter ten digits and use letters and spaces for the subject and description. |
| [Confirmation](grievenceFinal.html) | See the final page of the demo. The success message is static and no email or phone notification is sent. |

## Behind the pages

The [stylesheet](styling.css) defines the site's visual treatment. The homepage keeps the carousel timer and slide controls in [index.html](index.html). The form's `data()` function in [index2.html](index2.html) checks entries before the browser navigates to the confirmation page.

To experiment with the gallery, change the interval in `setInterval` from `5000` to `8000`, reload the homepage and check that the arrows still work between automatic transitions.
