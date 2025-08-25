<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Task 3 - Responsive + Interactive + API</title>
  <style>
    /* Basic Reset */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #f0f0f5;
      color: #333;
      line-height: 1.6;
    }

    header {
      background: #4a90e2;
      color: white;
      padding: 1rem;
      text-align: center;
    }

    main {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
      padding: 20px;
    }

    section {
      background: white;
      border-radius: 8px;
      padding: 1rem;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    h2 {
      margin-bottom: 10px;
      color: #4a90e2;
    }

    /* Carousel Styles */
    .carousel {
      position: relative;
      overflow: hidden;
      height: 200px;
    }

    .carousel img {
      width: 100%;
      height: 200px;
      object-fit: cover;
      display: none;
    }

    .carousel img.active {
      display: block;
    }

    .carousel-buttons {
      margin-top: 10px;
      text-align: center;
    }

    .carousel-buttons button {
      margin: 0 5px;
      padding: 8px 12px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      background: #4a90e2;
      color: white;
    }

    /* Joke section */
    #joke {
      margin-top: 10px;
      padding: 10px;
      background: #f9f9f9;
      border-radius: 5px;
      min-height: 40px;
    }

    /* Responsive Design: Mobile first */
    @media (max-width: 768px) {
      main {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>Task 3 Project: Responsive + Interactive + API</h1>
  </header>

  <main>
    <!-- Section 1: Carousel -->
    <section>
      <h2>Image Carousel</h2>
      <div class="carousel">
        <img src="https://picsum.photos/id/1015/600/200" class="active" alt="Image 1">
        <img src="https://picsum.photos/id/1016/600/200" alt="Image 2">
        <img src="https://picsum.photos/id/1018/600/200" alt="Image 3">
      </div>
      <div class="carousel-buttons">
        <button id="prev">Prev</button>
        <button id="next">Next</button>
      </div>
    </section>

    <!-- Section 2: Joke API -->
    <section>
      <h2>Get a Random Joke</h2>
      <button id="getJoke">Tell me a Joke</button>
      <div id="joke">Click the button to load a joke!</div>
    </section>
  </main>

  <script>
    // Carousel Logic
    const images = document.querySelectorAll(".carousel img");
    let currentIndex = 0;

    function showImage(index) {
      images.forEach((img, i) => {
        img.classList.toggle("active", i === index);
      });
    }

    document.getElementById("prev").addEventListener("click", () => {
      currentIndex = (currentIndex - 1 + images.length) % images.length;
      showImage(currentIndex);
    });

    document.getElementById("next").addEventListener("click", () => {
      currentIndex = (currentIndex + 1) % images.length;
      showImage(currentIndex);
    });

    // Joke API Logic
    const jokeDiv = document.getElementById("joke");
    document.getElementById("getJoke").addEventListener("click", () => {
      fetch("https://official-joke-api.appspot.com/random_joke")
        .then(res => res.json())
        .then(data => {
          jokeDiv.innerHTML = `<strong>${data.setup}</strong><br>${data.punchline}`;
        })
        .catch(() => {
          jokeDiv.textContent = "Oops! Couldn't fetch a joke.";
        });
    });
  </script>
</body>
</html>
