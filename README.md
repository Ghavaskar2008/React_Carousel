# Ex05 Image Carousel
## Date:01.12.2026

## AIM
To create a Image Carousel using React 

## ALGORITHM
### STEP 1 Initial Setup:
Input: A list of images to display in the carousel.

Output: A component displaying the images with navigation controls (e.g., next/previous buttons).

### Step 2 State Management:
Use a state variable (currentIndex) to track the index of the current image displayed.

The carousel starts with the first image, so initialize currentIndex to 0.

### Step 3 Navigation Controls:
Next Image: When the "Next" button is clicked, increment currentIndex.

If currentIndex is at the end of the image list (last image), loop back to the first image using modulo:
currentIndex = (currentIndex + 1) % images.length;

Previous Image: When the "Previous" button is clicked, decrement currentIndex.

If currentIndex is at the beginning (first image), loop back to the last image:
currentIndex = (currentIndex - 1 + images.length) % images.length;

### Step 4 Displaying the Image:
The currentIndex determines which image is displayed.

Using the currentIndex, display the corresponding image from the images list.

### Step 5 Auto-Rotation:
Set an interval to automatically change the image after a set amount of time (e.g., 3 seconds).

Use setInterval to call the nextImage() function at regular intervals.

Clean up the interval when the component unmounts using clearInterval to prevent memory leaks.

## PROGRAM
App.jsx
```
import React, { useState, useEffect } from "react";
import "./App.css";

function App() {
  const images = [
    "https://images.unsplash.com/photo-1506744038136-46273834b3fb?w=900",
    "https://images.unsplash.com/photo-1470770841072-f978cf4d019e?w=900",
    "https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=900",
    "https://images.unsplash.com/photo-1470252649378-9c29740c9fa8?w=900"
  ];

  const [currentIndex, setCurrentIndex] = useState(0);

  // Next image
  const nextImage = () => {
    setCurrentIndex((prev) => (prev + 1) % images.length);
  };

  // Previous image
  const previousImage = () => {
    setCurrentIndex(
      (prev) => (prev - 1 + images.length) % images.length
    );
  };

  // Automatic image rotation
  useEffect(() => {
    const interval = setInterval(() => {
      nextImage();
    }, 3000);

    return () => clearInterval(interval);
  }, []);

  return (
    <div className="container">
      <h1>Image Carousel</h1>

      <div className="carousel">
        <img
          src={images[currentIndex]}
          alt="Carousel"
        />

        <div className="buttons">
          <button onClick={previousImage}>
            Previous
          </button>

          <button onClick={nextImage}>
            Next
          </button>
        </div>

        <p>
          Image {currentIndex + 1} of {images.length}
        </p>
      </div>
    </div>
  );
}

export default App;
```
App.css
```
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background-color: #eaf2f8;
}

.container {
  text-align: center;
  padding: 40px 15px;
}

h1 {
  color: #1a5276;
  margin-bottom: 25px;
}

.carousel {
  max-width: 700px;
  margin: auto;
  background: white;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.2);
}

.carousel img {
  width: 100%;
  height: 350px;
  object-fit: cover;
  border-radius: 10px;
}

.buttons {
  margin-top: 20px;
}

button {
  padding: 10px 25px;
  margin: 5px;
  background-color: #2471a3;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background-color: #154360;
}

p {
  margin-top: 15px;
  font-weight: bold;
  color: #333;
}

@media (max-width: 600px) {
  .carousel img {
    height: 220px;
  }
}
```

## OUTPUT
![alt text](<Screenshot 2026-12-01 152109.png>)
![alt text](<Screenshot 2026-12-01 152114.png>)
![alt text](<Screenshot 2026-12-01 152118.png>)


## RESULT
The program for creating Image Carousel using React is executed successfully.