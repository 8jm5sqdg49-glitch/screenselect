<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="ScreenSelect final application documentation by Jaymie Louis.">
<title>ScreenSelect | Final Application Documentation</title>
<style>
:root{--navy:#172554;--orange:#fb923c;--ink:#17233b;--muted:#526174;--border:#d8e0eb;--paper:#f1f5f9;--white:#fff}
*{box-sizing:border-box}
body{margin:0;background:var(--paper);color:var(--ink);font-family:Arial,sans-serif;line-height:1.65}
a{color:#1d4ed8}
a:focus-visible{outline:3px solid var(--orange);outline-offset:4px}
header{background:var(--navy);color:white;padding:42px 24px 35px}
.wrap{max-width:1040px;margin:auto}
header h1{font-size:clamp(2.2rem,6vw,3.5rem);line-height:1.07;margin:6px 0 12px}
header p{margin:0;max-width:720px;color:#dbeafe}
.brand{font-size:1rem;font-weight:bold;color:#fdba74;margin-bottom:12px}
header .byline{font-size:.9rem;margin-top:15px;color:#e2e8f0}
nav{background:#fff;border-bottom:1px solid var(--border)}
nav .wrap{display:flex;flex-wrap:wrap;gap:8px 24px;padding:12px 24px}
nav a{font-weight:bold;text-decoration:none;color:var(--navy)}
main{padding:26px 24px 50px}
section{background:white;border:1px solid var(--border);border-radius:12px;padding:25px;margin:0 0 22px}
h2{font-size:1.55rem;line-height:1.2;color:var(--navy);margin:0 0 16px}
h3{font-size:1.08rem;margin:0;color:var(--navy)}
p{margin:0 0 12px}
.site-link{display:inline-block;background:var(--orange);padding:10px 16px;border-radius:6px;color:var(--navy);font-weight:bold;text-decoration:none}
.url{font-size:.96rem;overflow-wrap:anywhere;margin-top:10px}
.map-root{padding:12px;background:var(--navy);color:white;border-radius:8px;text-align:center;font-weight:bold}
.map-branches{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;position:relative;margin-top:18px}
.map-group{border:1px solid var(--border);border-top:3px solid var(--orange);border-radius:6px;padding:12px;background:#f8fafc}
.map-group ul{margin:6px 0 0;padding-left:20px}
.map-group a{text-decoration:none}
.control-table{width:100%;border-collapse:collapse;text-align:left;margin:9px 0 22px}
.control-table th{background:#e8eef8;color:var(--navy);font-size:.87rem}
.control-table td,.control-table th{padding:10px;vertical-align:top;border-bottom:1px solid var(--border)}
.control-table td:first-child{font-weight:bold;width:28%}
.page-heading{border-top:1px solid var(--border);padding-top:20px;margin-top:20px;scroll-margin-top:16px}
.note{color:var(--muted);font-size:.95rem}
footer{text-align:center;color:#475569;padding:0 20px 30px;font-size:.9rem}
@media(max-width:600px){header{padding:30px 16px}main{padding:16px 12px 30px}section{padding:16px}.map-branches{grid-template-columns:1fr}nav .wrap{padding:12px 16px}.control-table td,.control-table th{padding:8px;overflow-wrap:anywhere}}
</style>
</head>
<body>
<header><div class="wrap"><div class="brand">ScreenSelect</div><h1>Final Application Documentation</h1><p>A guide to navigating the movie favorites application, its controls, and how it saves user data.</p><p class="byline">Jaymie Louis · CEN1400 Mobile Application Development · Rasmussen University</p></div></header>
<nav aria-label="Documentation navigation"><div class="wrap"><a href="#purpose">Purpose</a><a href="#site-map">Site map</a><a href="#controls">Buttons and actions</a><a href="#production">Production site</a></div></nav>
<main class="wrap">
<section id="purpose"><h2>Purpose of ScreenSelect</h2><p>ScreenSelect is a mobile-friendly movie favorites application created to help movie fans discover recommended films, browse by genre, build a watchlist, and keep a personal collection of movies. Visitors can search the movie library and reviews, enter movie details, rate and review films, and mark movies as favorites.</p><p>The application uses HTML, CSS, JavaScript, jQuery Mobile-compatible styling, and three custom ThemeRoller swatches. Web Storage keeps personal movie records, favorites, and theme preferences in the current browser without requiring an account or database.</p></section>
<section id="site-map"><h2>Website structure and site map</h2><p>ScreenSelect uses a single HTML document with eleven navigable sections. The persistent main navigation links directly to every section; the groups below organize the sections by purpose.</p>
<div class="map-root">Home (#home) · Main navigation</div>
<div class="map-branches">
<div class="map-group"><h3>Discover movies</h3><ul><li><a href="#p-favorites">Favorite Movies</a></li><li><a href="#p-genres">Genres</a></li><li><a href="#p-recommendations">Movie Recommendations</a></li><li><a href="#p-watchlist">Movie Watchlist</a></li><li><a href="#p-reviews">Movie Reviews</a></li></ul></div>
<div class="map-group"><h3>Personal collection</h3><ul><li><a href="#p-library">Movie Library</a></li><li><a href="#p-add-movie">Add a Movie</a></li><li><a href="#p-saved">Saved Movies</a></li><li><a href="#p-my-favorites">My Saved Favorites</a></li></ul></div>
<div class="map-group"><h3>Information</h3><ul><li><a href="#p-about">About</a></li><li><a href="#p-home">Home</a></li></ul></div>
</div>
<p class="note" style="margin-top:15px">Key paths: Genres → filtered Favorite Movies; Movie Library → Add a Movie → Saved Movies; Movie Library → My Saved Favorites.</p>
</section>
<section id="controls"><h2>Buttons, user actions, and outcomes</h2><p>Use the following reference to understand what happens when each control is selected or used.</p>
<h3>Controls available on every section</h3>
<table class="control-table"><thead><tr><th scope="col">Button or control</th><th scope="col">User action and outcome</th></tr></thead><tbody>
<tr><td>Main navigation</td><td>Select Home, Favorite Movies, Genres, About, Movie Recommendations, Movie Watchlist, Movie Reviews, Movie Library, Add a Movie, Saved Movies, or My Saved Favorites. The app displays the corresponding section and updates the address hash. Selecting Favorite Movies in the main menu clears the genre filter.</td></tr>
<tr><td>A – Classic</td><td>Selects the navy and orange theme. The app remembers the choice in localStorage when storage is available.</td></tr>
<tr><td>B – Charcoal</td><td>Changes the visual theme to charcoal and saves the preference.</td></tr>
<tr><td>C – Green</td><td>Changes the visual theme to green and saves the preference.</td></tr>
<tr><td>Back</td><td>On non-home sections, returns to the previously visited app section when available; otherwise follows the section's default back link. Browser Back also supports hash navigation.</td></tr>
</tbody></table>
<h3 class="page-heading" id="p-home">Home (#home)</h3><p>Introduces ScreenSelect and its purpose. Use any main navigation button to open another section. The home section has no additional page-specific buttons.</p>
<h3 class="page-heading" id="p-favorites">Favorite Movies (#favorites)</h3><p>Displays the developer's curated movie cards.</p>
<table class="control-table"><thead><tr><th scope="col">Control</th><th scope="col">Action and outcome</th></tr></thead><tbody><tr><td>Show all favorite movies</td><td>Appears when a genre filter is active. Select it to remove the filter and restore every curated movie card.</td></tr><tr><td>Back</td><td>Returns to the prior section, or Home by default.</td></tr></tbody></table>
<h3 class="page-heading" id="p-genres">Genres (#genres)</h3><table class="control-table"><thead><tr><th scope="col">Control</th><th scope="col">Action and outcome</th></tr></thead><tbody>
<tr><td>Action Movies</td><td>Opens Favorite Movies showing action titles.</td></tr>
<tr><td>Comedy Movies</td><td>Opens Favorite Movies with the comedy filter. If no titles match, the app displays a no-results message.</td></tr>
<tr><td>Science Fiction</td><td>Shows movies classified as science fiction.</td></tr>
<tr><td>Drama Movies</td><td>Shows movies with drama in their genre.</td></tr>
<tr><td>Superhero Movies</td><td>Uses the action filter for the curated superhero/action titles.</td></tr>
<tr><td>Animated Movies</td><td>Shows movies classified as animation.</td></tr>
<tr><td>Back</td><td>Returns to the prior section or Home.</td></tr></tbody></table>
<h3 class="page-heading" id="p-about">About (#about)</h3><p>Provides information about the application, its author, and its development. Back returns to the previous section or Home.</p>
<h3 class="page-heading" id="p-recommendations">Movie Recommendations (#recommendations)</h3><p>Displays recommended movies and an ordered list. Back returns to the prior section or About. The movie list itself is informational.</p>
<h3 class="page-heading" id="p-watchlist">Movie Watchlist (#watchlist)</h3><p>Displays a sample list of movies to watch. Back returns to the prior section or Movie Recommendations. The sample watchlist has no edit or remove controls.</p>
<h3 class="page-heading" id="p-reviews">Movie Reviews (#reviews)</h3>
<table class="control-table"><thead><tr><th scope="col">Control</th><th scope="col">Action and outcome</th></tr></thead><tbody>
<tr><td>Search reviews</td><td>Type search terms; matching review entries remain visible and the result count updates.</td></tr>
<tr><td>Recommendation form</td><td>Enter your name and movie title, select a genre and rating from 1 to 5, then select Submit recommendation.</td></tr>
<tr><td>Submit recommendation</td><td>Adds the recommendation to the current review list, resets the form, clears the search and displays a thank-you message. The recommendation is for the current visit only.</td></tr>
<tr><td>Back</td><td>Returns to the prior section or Movie Watchlist.</td></tr></tbody></table>
<h3 class="page-heading" id="p-library">Movie Library (#library)</h3><p>Displays featured movie cards in a responsive four-column grid and a searchable movie list.</p><table class="control-table"><thead><tr><th scope="col">Control</th><th scope="col">Action and outcome</th></tr></thead><tbody>
<tr><td>Quick Navigation Panel</td><td>Select the panel heading to expand or collapse shortcuts to Home, Add a Movie, My Saved Favorites, and Saved Movies. Each shortcut opens its named section.</td></tr>
<tr><td>Search movie library</td><td>Type a title or genre to filter the visible list and update the matching movie count.</td></tr>
<tr><td>Add a movie</td><td>Opens the movie entry form.</td></tr>
<tr><td>Back</td><td>Returns to the prior section or Movie Reviews.</td></tr></tbody></table>
<h3 class="page-heading" id="p-add-movie">Add a Movie (#add-movie)</h3><table class="control-table"><thead><tr><th scope="col">Control</th><th scope="col">Action and outcome</th></tr></thead><tbody>
<tr><td>Movie form</td><td>Enter title, genre, release year, rating, and review. Check the favorite box to include the movie in My Saved Favorites.</td></tr>
<tr><td>Save movie</td><td>Validates the fields and stores the record using localStorage. A confirmation appears, the form resets, and the saved lists update. If storage fails, the app displays an error.</td></tr>
<tr><td>View saved movies</td><td>Opens Saved Movies to view personal entries.</td></tr>
<tr><td>Back</td><td>Returns to the prior section or Movie Library.</td></tr></tbody></table>
<h3 class="page-heading" id="p-saved">Saved Movies (#saved)</h3><table class="control-table"><thead><tr><th scope="col">Control</th><th scope="col">Action and outcome</th></tr></thead><tbody>
<tr><td>Search saved movies</td><td>Filters stored records by title, genre, or review text and updates the count.</td></tr>
<tr><td>Remove</td><td>Deletes the selected movie record from browser storage and refreshes the saved list and personal favorites list.</td></tr>
<tr><td>Add another movie</td><td>Opens Add a Movie for another entry.</td></tr>
<tr><td>Back</td><td>Returns to the prior section or Add a Movie.</td></tr></tbody></table>
<h3 class="page-heading" id="p-my-favorites">My Saved Favorites (#my-favorites)</h3><table class="control-table"><thead><tr><th scope="col">Control</th><th scope="col">Action and outcome</th></tr></thead><tbody>
<tr><td>Favorite movie form</td><td>Enter a movie title and choose its genre.</td></tr>
<tr><td>Save favorite</td><td>Marks a matching saved movie as a favorite or creates a new favorite record. The title appears in the personal favorites list and is stored in localStorage.</td></tr>
<tr><td>Remove favorite</td><td>Unmarks the movie as a favorite and updates the display and stored data. The saved movie record remains in Saved Movies.</td></tr>
<tr><td>Back</td><td>Returns to the prior section or Movie Library.</td></tr></tbody></table>
<p class="note">Personal movies, favorites, and theme preferences are stored on the same browser and website origin; they do not sync to other devices. Clearing site data removes them.</p>
</section>
<section id="production"><h2>Production website</h2><p>Visit the ScreenSelect application hosted on Rasmussen University's SOTD server.</p><a class="site-link" href="http://sotd.us/jaymielouis/module06project/index.html">Open ScreenSelect</a><p class="url"><a href="http://sotd.us/jaymielouis/module06project/index.html">http://sotd.us/jaymielouis/module06project/index.html</a></p></section>
</main>
<footer>ScreenSelect final documentation · Jaymie Louis · Module 06 Activity</footer>
</body>
</html>
