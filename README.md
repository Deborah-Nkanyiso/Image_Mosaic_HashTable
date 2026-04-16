# Image Mosaic Builder with Custom HashTable

A Java application that generates **photo mosaics** using a custom **HashTable** implementation with separate chaining. The program maps image patches from a tile sheet to a target image for efficient mosaic reconstruction.

**Author:** DN MBOYI  
**Student Number:** 222019179  
**Assignment:** HashTable Implementation + Image Mosaic  
**Course:** CSC03B3 (Data Structures / Java Programming)

---

## Project Description

This project demonstrates:
- A fully functional **generic HashTable<K,V>** with separate chaining
- Use of the HashTable to efficiently store and retrieve image patches
- Creation of artistic **photo mosaics** by replacing sections of a target image with best-matching tiles

### Key Components

- **HashTable<K,V>**: Custom hash table using DJB2 hash function and `PositionList` buckets
- **ImageMosaicBuilder**: Handles tile extraction, mapping, and mosaic reconstruction
- **Patch Matching**: Uses perceptual hashing or average color for tile selection

---

## Features

### HashTable Implementation (40 marks)
- Separate chaining collision resolution using `PositionList`
- DJB2 hash function (modified for bytes, integers, and strings)
- `put(K key, V value)`, `get(K key)`, `remove(K key)`
- `keys()` and `values()` iterators
- Dynamic bucket initialization

### Image Mosaic Functionality
- Extracts tiles from a tile sheet image
- Builds a lookup table (HashTable) for fast patch matching
- Reconstructs target image as a mosaic using best-matching tiles
- Supports variable patch sizes (e.g., 32x32)

---

## Files Included

- `HashTable.java` – Custom HashTable implementation (main focus)
- `Main.java` – Entry point that uses `ImageMosaicBuilder`
- `ImageMosaicBuilder.java` (assumed present)
- Supporting classes: `PositionList`, `Entry`, `Patch`, etc.

---

## Technologies Used

- **Hash Table** with Separate Chaining
- **DJB2 Hash Function**
- **Image Processing** (`BufferedImage`, `ImageIO`)
- **Generic Programming**
- **Iterator Pattern**

---

## How to Run

### Requirements:
- `tilesheet_pastel.png` – Tile sheet image
- `target.png` – Image to convert into a mosaic

### Compile and Run:
```bash
javac *.java
java Main
