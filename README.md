# Sports In The Numbers

Static hub for [sportsinthenumbers.com](https://sportsinthenumbers.com). It introduces the network and links to each channel site:

| Channel | Site | YouTube |
| --- | --- | --- |
| Basketball In The Numbers | https://basketball.sportsinthenumbers.com | https://www.youtube.com/@BasketballInTheNumbers |
| Football In the Numbers | https://nfl.sportsinthenumbers.com | https://www.youtube.com/channel/UCsG7OrMPR17yAfk06vEJjUg |
| Soccer In The Numbers | https://soccer.sportsinthenumbers.com | https://www.youtube.com/channel/UC2pdjD7HDV27K5sRl4hFGRA |
| Golf In The Numbers | https://golf.sportsinthenumbers.com | (not yet created; add the link on the Golf card in `index.html`) |
| Baseball In The Numbers | https://baseball.sportsinthenumbers.com | (not yet created; add the link on the Baseball card in `index.html`) |

The page is plain HTML and CSS. No analytics.

## Preview

```bash
python3 -m http.server 8080
```

Open `http://127.0.0.1:8080/`.

## Deploy

GitHub Actions (`.github/workflows/pages.yml`) publishes the site to GitHub Pages on every push to `main`. In the repo settings, set Pages → Build and deployment → Source to **GitHub Actions**.

`CNAME` is `sportsinthenumbers.com`. Point the apex DNS at GitHub Pages.

Headings use [Montserrat](https://github.com/JulietaUla/Montserrat), licensed under the SIL Open Font License. See `assets/fonts/OFL.txt`.
