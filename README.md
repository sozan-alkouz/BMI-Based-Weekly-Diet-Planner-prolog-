# 🥗 BMI-Based Weekly Diet Planner (Prolog)

A Prolog-based expert system that generates a **personalized weekly diet plan** based on the user's **BMI (Body Mass Index)** and food preferences.

---

## ✨ Features

✅ Calculate BMI using weight and height

✅ Classify users into health categories:

* 🟢 Normal
* 🟡 Mild Obesity
* 🟠 Moderate Obesity
* 🔴 Severe Obesity

✅ Generate a complete **7-day meal plan**

✅ Filter out meals containing disliked foods automatically

✅ Apply recursive logic for meal filtering and selection

✅ Provide fallback meal recommendations when no suitable meals remain

---

## 🧠 Concepts Used

* 📚 Knowledge Base (Facts)
* ⚙️ Rules
* 🔄 Recursion
* 📋 List Processing
* 🎯 Pattern Matching
* ⌨️ User Input / Output
* 🤖 Expert System Design

---

## 🚀 How It Works

1. Enter your **name**, **weight**, **height**, and **disliked foods**.
2. The system calculates your **BMI**.
3. A health category is determined based on the BMI value.
4. Suitable meals are retrieved from the knowledge base.
5. Meals containing disliked ingredients are removed.
6. A personalized **weekly diet plan** is generated and displayed.

---

## 📝 Example Input

```prolog
Name: Sozan
Weight: 80
Height: 165
Dislikes: [fish, tuna]
```

---

## 📅 Output

A personalized **7-day diet plan** containing daily:

* 🍳 Breakfast
* 🍛 Lunch
* 🥗 Dinner

Recommendations tailored to the user's BMI category and food preferences.

---

## 🛠️ Technologies

* SWI-Prolog
* Logic Programming
* Rule-Based Expert Systems

---

### 💡 Project Goal

To demonstrate the use of **logic programming, recursion, and expert system concepts** in building an intelligent diet recommendation system.
