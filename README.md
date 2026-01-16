## Author

**Siddharth Shinde**
Software Engineer | Full Stack & Machine Learning Enthusiast

# MoodieFoodie

*Food for Every Mood*

**Created by: Siddharth Shinde**

---

## Project Overview

**MoodieFoodie** is an innovative web application that recommends food based on a user’s mood using machine learning and delivers it directly to their doorstep.

At first glance, it may seem similar to existing food delivery platforms. However, MoodieFoodie introduces a **completely new approach** to food recommendation and ordering, focusing on **smart decision-making, emotional context, and inclusivity of small sellers**.

---

## What Makes MoodieFoodie Unique?

### 1. Smart Restaurant Recommendation System

Unlike traditional food delivery apps that allow filtering by only one criterion at a time, MoodieFoodie recommends restaurants by **combining three critical parameters simultaneously**:

* User ratings
* Cost for two people
* Distance from the user

This ensures that users are presented with the **most optimal restaurants** without having to compromise between price, quality, or proximity.

### 2. Mood-Based Food Recommendation

Many users struggle with deciding *what to eat*. MoodieFoodie solves this by recommending food based on the user’s **current mood**.

Supported moods include:

* Happie
* Sadie
* Angrie
* Dehydrat-ie
* Depress-ie
* Excit-ie
* Unwell-ie

The system learns from **previous users’ moods and their food orders**, continuously improving recommendation accuracy over time.

### 3. Additional Smart Ordering Features

MoodieFoodie also provides:

* Most ordered food items by time of day
* Restaurants with the fastest delivery time
* Top searched food items

These features help users make quicker and smarter decisions.

### 4. Supporting Small-Scale Sellers

MoodieFoodie allows users to order items that traditional platforms often ignore, such as:

* Tea
* Juices
* Chocolates

A dedicated **“Wanna Sell on MoodieFoodie”** option enables small businesses, tea vendors, and home-based sellers to expand their reach by selling online.

---

## Working and Implementation

### Restaurant Ranking Logic

Restaurants are ranked using three parameters:

* **User Ratings**:

  * Users rate restaurants after ordering.
  * Ratings are dynamically updated using a mathematical average.
  * The total number of ratings is stored for accuracy.

* **Cost for Two**:

  * Stored at the time of restaurant registration.

* **Distance**:

  * Restaurant geocodes are stored in the database.
  * User location is fetched using the **Google Maps API** to calculate distance.

### Machine Learning Model

* A **Logistic Regression** model is used.
* User selection among recommended restaurants is treated as training data.
* The model improves its accuracy as more users interact with the system.

### Mood-Based Learning

* Users specify their mood before placing an order.
* Mood and food order combinations are used to train the recommendation algorithm.
* Accuracy improves with increasing data.

### Seller Registration

* Small-scale sellers can register using a simple form to list their products.

---

## Installation Requirements

```
Framework: Django (Version 1.11.8)
Language: Python (Version 3.6.3)

Required Libraries:
- Bootstrap 3
- numpy
- sklearn
- bcrypt
- django[argon]
```

Install dependencies using:

```
pip install package-name
```

---

## How to Run the Project

```
python manage.py runserver
```

Copy the generated URL and open it in your preferred browser.

---

## Installation

Install my-project with npm

```bash
npm install my-project
cd my-project
```

## Usage/Examples

```javascript
import Component from 'my-project'

function App() {
  return <Component />
}
```

## License

[MIT](https://choosealicense.com/licenses/mit/)