# Pagliaroom

Website of Pagliaroom, a renovated stone "pagliarola" for two guests in Santo Stefano Quisquina, Sicily. It's a single static page in English and Italian with booking requests by email, a 3D model of the house, a guestbook and the project story.

## Files

- `index.html`: the whole site (styles and scripts inline)
- `assets/photos/`: photos, drawings and the Pagliaroom logo
- `assets/audio/`: the record-player music used in the 3D model
- `assets/availability.txt`: booked dates for the availability calendar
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

## Availability calendar (update it in 1 minute)

The "Check availability" calendar shows free days in green and booked nights in red. It reads `assets/availability.txt`.

To add a booking from your computer or phone:

1. On github.com, open your repository and click `assets` > `availability.txt`.
2. Click the pencil icon (Edit this file).
3. At the bottom, add one line for the stay: check-in date `to` check-out date, for example `2027-03-12 to 2027-03-16`. For a single night, write only the date: `2027-04-02`.
4. Click "Commit changes".

The website updates within a minute or two (GitHub Pages can cache files for up to about 10 minutes). To free dates again, delete the line. Optional: `open-until: 2027-10-31` shows every later day as booked.

## Booking

Requests are prepared in the guest's own email app and sent to info@pagliaroom.com. Guests pick their dates on the availability calendar: only free nights, from today onwards, with a minimum stay of 2 nights. To change the contact address, the price per night or the minimum stay, edit `HOST` and `MIN_N` in `index.html`.

## Guest guide

The footer links to a guest guide (`#guide`) that opens with the password `paglia`. Fill in the details (host phone, Wi-Fi, where things are, rubbish collection days) in the `GUIDE` list in `index.html`; empty values show "to be added". This is a light lock: the guide's text can still be read in the page source.

## External services

three.js (3D model) loads from cdn.jsdelivr.net and fonts from Google Fonts.
