# Chipper UI Transfer App (Flutter)

## 📌 Overview

Chipper UI Transfer App is a Flutter-based wallet and transfer dashboard UI built to explore and implement advanced scrolling behavior using `SliverAppBar` within a `CustomScrollView`.

The primary purpose of this project was to gain hands-on experience with sliver-based layouts and understand how multiple `SliverAppBar` components interact within a single scrollable screen.

This project focuses on layout engineering and UI architecture rather than backend functionality.

---

## 🎯 Project Motivation

This project was created specifically to:

- Practice using `SliverAppBar`
- Understand floating, pinned, and expanded behaviors
- Build a structured scroll-driven dashboard
- Improve layout composition skills in Flutter
- Move beyond beginner-level `Column` and `ListView` layouts

The goal was to intentionally design a layered UI using slivers.

---

## ✨ Features

### 🟣 Multiple SliverAppBars
- Floating header section
- Expanded wallet balance section
- Pinned quick actions section
- FlexibleSpaceBar integration

### 💰 Wallet Balance Display
- Prominent balance visualization
- Scroll-collapsing behavior
- Dynamic header transitions

### ⚡ Quick Action Section
- Send
- Receipt
- Top Up

Built using a reusable helper widget for consistency.

### 📜 Recent Transactions List
- Implemented using `SliverList`
- Dynamically generated demo transactions
- Positive and negative transaction styling
- Color-coded indicators
- Directional arrow icons

### 🧩 Reusable Components
- `_buildQuickAction`
- `_buildTransactionTile`

These helper widgets improve code readability and maintainability.

### 🟪 Bottom Section
- Implemented using `SliverFillRemaining`
- Demonstrates full scroll completion behavior

---

## 🧱 What Makes It Work

This project functions because of:

### ✔ CustomScrollView
Acts as the main scroll container that allows multiple slivers to coexist smoothly.

### ✔ SliverAppBar Configurations
Different configurations (`floating`, `pinned`, `expandedHeight`) create dynamic scroll effects.

### ✔ FlexibleSpaceBar
Enables collapsible header behavior.

### ✔ SliverList Delegation
Efficiently builds transaction items when needed.

### ✔ Stateless Architecture
Keeps the app lightweight and focused on layout behavior.

---

## 🏗️ Layout Structure

The UI is structured as:

1. Greeting Header Sliver
2. Balance Display Sliver
3. Quick Actions Sliver (Pinned)
4. Section Label
5. Transactions SliverList
6. Bottom SliverFillRemaining Section

All sections exist inside a single `CustomScrollView`.

---

## 🚀 Getting Started

### Prerequisites
- Flutter SDK installed
- Dart SDK installed
- Android Studio or VS Code

### Installation

Clone the repository:

```bash
git clone https://github.com/Obadofin/Chipper-UI-Transfer-App-.git
