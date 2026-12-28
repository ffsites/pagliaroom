# Pagliaroom

Website of Pagliaroom, a renovated stone "pagliarola" for two guests in Santo Stefano Quisquina, Sicily. It's a single static page in English and Italian with booking requests by email, a 3D model of the house, a guestbook and the project story.

## Files

- `index.html`: the whole site (styles and scripts inline)
- `assets/photos/`: photos, drawings and the Pagliaroom logo
- `assets/audio/`: the record-player music used in the 3D model
- `assets/reviews.json`: approved guestbook messages (an empty list for now)

## Publish on GitHub Pages

1. Create a repository and upload these files, keeping the folder structure.
2. In the repository, go to Settings > Pages, choose "Deploy from a branch", then select the `main` branch and `/ (root)`.
3. The site appears at `https://<your-user>.github.io/<repository>/`.

## Preview on your computer

Use a small local server instead of double-clicking `index.html`, because browsers block the 3D textures and the music from `file://` pages:

    python3 -m http.server 8000

Then open http://localhost:8000.

## Guestbook

On GitHub Pages, new guestbook messages are sent to info@pagliaroom.com by email. To publish an approved message, add it to `assets/reviews.json`:

    [
      {"name": "Anna", "from": "Milano", "stay": "2027-05", "rating": 5,
       "message": "…", "at": "2027-05-20T10:00:00Z"}
    ]

`from`, `stay` (YYYY-MM) and `rating` (1 to 5) are optional.

## Booking

Requests are prepared in the guest's own email app and sent to info@pagliaroom.com. The calendar only allows dates from today onwards, with a minimum stay of 2 nights. To change the contact address, the price per night or the minimum stay, edit `HOST` and `MIN_N` in `index.html`.

## External services

three.js (3D model) loads from cdn.jsdelivr.net and fonts from Google Fonts.
