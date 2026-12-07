
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Popcorn Plus</title>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background: #101010;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 22px 5%;
  background: #080808;
  position: sticky;
  top: 0;
  z-index: 10;
  gap: 15px;
  flex-wrap: wrap;
}

.logo {
  color: #e50914;
  font-size: 28px;
  font-weight: 900;
}

.logo span {
  color: white;
}

nav a {
  color: white;
  text-decoration: none;
  margin: 0 12px;
}

nav a:hover {
  color: #e50914;
}

.search {
  padding: 11px;
  border: 1px solid #555;
  border-radius: 6px;
  background: #222;
  color: white;
  width: 190px;
}

.hero {
  min-height: 390px;
  padding: 90px 7%;
  background:
    linear-gradient(90deg, #101010 15%, #101010aa 65%, transparent),
    linear-gradient(0deg, #101010, transparent),
    url("https://images.unsplash.com/photo-1489599849927-2ee91cede3ba?w=1600");
  background-size: cover;
  background-position: center;
}

.hero h1 {
  font-size: clamp(35px, 6vw, 60px);
  margin-bottom: 15px;
}

.hero p {
  max-width: 470px;
  color: #ddd;
  line-height: 1.6;
  margin-bottom: 22px;
}

.btn {
  display: inline-block;
  background: #e50914;
  color: white;
  text-decoration: none;
  padding: 13px 22px;
  border: none;
  border-radius: 5px;
  font-weight: bold;
  cursor: pointer;
}

.btn:hover {
  background: #b20710;
}

.section {
  padding: 25px 5%;
}

.section h2 {
  margin-bottom: 20px;
}

.categories {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
  margin-bottom: 25px;
}

.category {
  background: #292929;
  border: 1px solid #444;
  padding: 10px 18px;
  color: white;
  border-radius: 20px;
  cursor: pointer;
}

.category.active,
.category:hover {
  background: #e50914;
  border-color: #e50914;
}

.movies {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(165px, 1fr));
  gap: 20px;
}

.movie {
  background: #1b1b1b;
  border-radius: 9px;
  overflow: hidden;
  transition: transform .2s;
}

.movie:hover {
  transform: scale(1.04);
}

.poster {
  height: 245px;
  background-size: cover;
  background-position: center;
  display: flex;
  align-items: end;
  padding: 15px;
  position: relative;
}

.poster::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(transparent, #000c);
}

.poster h3 {
  position: relative;
  z-index: 1;
  font-size: 21px;
}

.movie-info {
  padding: 13px;
}

.movie-info p {
  color: #aaa;
  font-size: 13px;
  margin: 7px 0 12px;
}

.movie-info button {
  width: 100%;
  margin-top: 7px;
}

.trailer-btn {
  background: #333;
  color: white;
  border: 1px solid #555;
  padding: 10px;
  border-radius: 5px;
  cursor: pointer;
}

.trailer-btn:hover {
  background: #555;
}

.empty {
  color: #aaa;
  padding: 25px 0;
  grid-column: 1 / -1;
}

footer {
  background: #080808;
  color: #888;
  text-align: center;
  padding: 30px;
  margin-top: 45px;
  line-height: 1.8;
}

@media(max-width:600px) {
  header {
    justify-content: center;
  }

  nav {
    order: 3;
    width: 100%;
    text-align: center;
  }

  .search {
    width: 100%;
  }

  .hero {
    min-height: 330px;
    padding-top: 65px;
  }

  .movies {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .poster {
    height: 210px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">POPCORN <span>PLUS</span></div>

  <nav>
    <a href="#">Home</a>
    <a href="#movies">Movies</a>
    <a href="#movies">Browse</a>
  </nav>

  <input
    class="search"
    id="search"
    type="text"
    placeholder="Search movies..."
  >
</header>

<section class="hero">
  <h1>Welcome to Popcorn Plus 🍿</h1>
  <p>
    Your next movie night starts here.
    Discover classic movies, explore genres,
    and find free movies to watch.
  </p>
  <a href="#movies" class="btn">Explore Movies</a>
</section>

<section class="section" id="movies">

  <h2>🎬 Explore Movies</h2>

  <div class="categories" id="categories">
    <button class="category active" data-category="All">All</button>
    <button class="category" data-category="Adventure">Adventure</button>
    <button class="category" data-category="Comedy">Comedy</button>
    <button class="category" data-category="Horror">Horror</button>
    <button class="category" data-category="Action">Action</button>
    <button class="category" data-category="Drama">Drama</button>
  </div>

  <div class="movies" id="movieGrid"></div>

</section>

<footer>
  <h2 class="logo">POPCORN <span>PLUS</span></h2>
  <p>Your free movie discovery website.</p>
  <p>Only watch content that is legally available to you.</p>
  <p>© 2026 Popcorn Plus</p>
</footer>

<script>
const movies = [
  {
    title: "Night of the Living Dead",
    year: 1968,
    genre: "Horror",
    description: "A classic zombie horror film.",
    image: "https://images.unsplash.com/photo-1509248961158-e54f6934749c?w=500",
    watch: "https://archive.org/details/night_of_the_living_dead"
  },
  {
    title: "The General",
    year: 1926,
    genre: "Action",
    description: "A classic silent comedy adventure.",
    image: "https://images.unsplash.com/photo-1519608487953-e999c86e7455?w=500",
    watch: "https://archive.org/details/TheGeneral1926"
  },
  {
    title: "His Girl Friday",
    year: 1940,
    genre: "Comedy",
    description: "A fast-paced classic newspaper comedy.",
    image: "https://images.unsplash.com/photo-1485846234645-a62644f84728?w=500",
    watch: "https://archive.org/details/his_girl_friday"
  },
  {
    title: "Sherlock Jr.",
    year: 1924,
    genre: "Adventure",
    description: "A silent-film comedy adventure.",
    image: "https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=500",
    watch: "https://archive.org/details/SherlockJr"
  },
  {
    title: "The Little Shop of Horrors",
    year: 1960,
    genre: "Comedy",
    description: "A quirky cult comedy classic.",
    image: "https://images.unsplash.com/photo-1518709268805-4e9042af9f23?w=500",
    watch: "https://archive.org/details/little_shop_of_horrors"
  },
  {
    title: "Charade",
    year: 1963,
    genre: "Drama",
    description: "A classic mystery and suspense film.",
    image: "https://images.unsplash.com/photo-1519608487953-e999c86e7455?w=500",
    watch: "https://archive.org/details/Charade1963"
  }
];

const grid = document.getElementById("movieGrid");
const search = document.getElementById("search");
const categoryButtons = document.querySelectorAll(".category");

let activeCategory = "All";

function displayMovies() {
  const query = search.value.toLowerCase();

  const filtered = movies.filter(movie => {
    const matchesSearch =
      movie.title.toLowerCase().includes(query) ||
      movie.genre.toLowerCase().includes(query);

    const matchesCategory =
      activeCategory === "All" ||
      movie.genre === activeCategory;

    return matchesSearch && matchesCategory;
  });

  grid.innerHTML = "";

  if (filtered.length === 0) {
    grid.innerHTML =
      '<p class="empty">No movies found. Try another search!</p>';
    return;
  }

  filtered.forEach(movie => {
    const card = document.createElement("article");
    card.className = "movie";

    card.innerHTML = `
      <div class="poster"
        style="background-image: linear-gradient(0deg,#0008,transparent), url('${movie.image}')">
        <h3>${movie.title}</h3>
      </div>

      <div class="movie-info">
        <h3>${movie.title}</h3>
        <p>${movie.year} • ${movie.genre}</p>
        <p>${movie.description}</p>

        <a class="btn" href="${movie.watch}"
          target="_blank" rel="noopener noreferrer"
          style="display:block;text-align:center">
          Watch Movie
        </a>

        <button class="trailer-btn" style="width:100%"
          onclick="openTrailer('${encodeURIComponent(movie.title)}')">
          ▶ Find Trailer
        </button>
      </div>
    `;

    grid.appendChild(card);
  });
}

function openTrailer(title) {
  window.open(
    "https://www.youtube.com/results?search_query=" +
    title + "+official+trailer",
    "_blank",
    "noopener"
  );
}

search.addEventListener("input", displayMovies);

categoryButtons.forEach(button => {
  button.addEventListener("click", () => {
    categoryButtons.forEach(b => b.classList.remove("active"));

    button.classList.add("active");
    activeCategory = button.dataset.category;

    displayMovies();
  });
});

displayMovies();
</script>

</body>
</html>
