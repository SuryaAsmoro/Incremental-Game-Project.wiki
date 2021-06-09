Technical Design Document
# Incremental Game Project

## 1. Introduction
Incremental game project merupakan sebuah minimum viable product dari sebuah game clicker incremental. Player memainkan game ini dengan cara mengklik pada layar dan mendapatkan resource yang dapat digunakan untuk melakukan upgrade. Struktur programming yang digunakan merupakan Object Oriented.

### 1.1 Purpose & Objective
Incremental game project dibuat untuk dimainkan secara casual disela- sela waktu senggang. Pemain dapat memperbesar resource yang dimilikinya dan bersaing dengan pemain- pemain lain.

### 1.2 Project Scope
Fitur- fitur yang akan diimplementasikan adalah sebagai berikut:
a) Auto-Collect System
b) Incermental Tap
c) Resource Upgrade and Resource Unlock
d) Achievement
e) Online player data storage
 
 
 
## 2. Technical Overview
### 2.1 Target System Requirements
Platform/OS: Android 4.1 API Level 16
RAM: 512 MB

### 2.2 Tool Used
Java SDK => jdk_v1.8.0 and jre_v1.8.0
Unity => version 2018.3.6f1

### 2.3 Engine and Middleware
Game akan dibuat menggunakan Unity 2D

### 2.4 File Format
Assets => .png
Code Script => .cs

### 2.5 Technical Code
Platform => Android Mobile
Programming language => C#



## 3. Technical Feature
### 3.1 Auto-Collect System
Pada game ini developer akan membuat sistem auto collect yang akan mengenerate resource berupa gold ketika player men-tap layar. angka dari jumlah resource yang didapat akan muncul pada posisi dimana player melakukan tap.

### 3.1.1 menggunakan fungsi Raycast dari package Unity.Engine
fungsi raycast digunakan untuk mengetahui posisi tap dari player. Inheritance dari class Pointer juga digunakan

### 3.1.2 Solusi 2
membuat script untuk menentukan posisi click yang didapat dari player secara custom.

### 3.1.3 Selected Implementation
menggunakan fungsi raycast bawaan unity merupakan pilihan yang paling tepat untuk saat ini. faktor utamanyaselain kemudahan adalah karena waktu yang terbatas. cara ini juga memungkinkan lebih banyak fiur lain yang dapat dikembangkan.

 

## 4. Technical Design
### Class Diagram
![](https://drive.google.com/file/d/10sigHQZmZxRRz4Po8C35iacLLmPQvEg4/view?usp=sharing)

###