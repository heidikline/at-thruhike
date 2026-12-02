Appalachian Trail, southbound 2025: photo map
=============================================

To put it online (free, about two minutes):
  Netlify Drop: go to https://app.netlify.com/drop and drag this whole
  "at-photo-map" folder onto the page. Sign in to keep the site and pick a name.
  (GitHub Pages works too: upload the folder's contents to a repository and
  turn on Pages in its settings.)

To show it inside your ArcGIS StoryMap, add an Embed block with the site's URL.

Changing captions (no code)
  Captions live in captions.csv: one row per photo, with the columns
  Photo file, State, Date, Caption, Remove.
  1. Open captions.csv in Excel or Google Sheets (or download your caption sheet as a CSV).
  2. Edit the Caption column. Put TRUE in Remove to hide a photo. Leave Photo file as is.
  3. Save as CSV with the same name, captions.csv.
  4. On GitHub, open your site's repository, click "Add file" > "Upload files",
     drop in captions.csv, and click "Commit changes". The site updates in a minute or two.
  A photo that is missing from captions.csv still shows, without a caption.

What's inside
  index.html  the whole page (map engine, layout, behaviour)
  data.json   one record per photo: file, state, day, date, location (no captions)
  captions.csv the captions (edit this one)
  trail.json  official A.T. treadway (ATC/NPS), simplified, with mileage per point
  media/      web-sized photos (1600 px), thumbnails, and compressed videos

Basemap (Mapbox):
  Open index.html in a text editor and find "BASEMAP SETTINGS" near the top of the script.
  Paste your Mapbox public token between the quotes of MAPBOX_TOKEN = '' .
  MAPBOX_STYLE defaults to Mapbox Outdoors. To use your own Mapbox Studio style, paste its
  style URL (mapbox://styles/yourname/xxxxxxxx) there instead.
  In your Mapbox account, restrict the token to your site's address (URL restrictions).
  With no token, the map falls back to Esri shaded relief.
Opening index.html straight from your computer will not load the data; it needs to be served.
