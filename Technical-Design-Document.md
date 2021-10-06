# Technical Design Document - [Incremental Game]

## Content Version History


## Table of Content  
- [Technical Design Document - [Incremental Game]](#technical-design-document----incremental-game-)
  * [Content Version History](#content-version-history)
  * [Table of Content](#table-of-content)
  * [1. Introduction](#1-introduction)
  * [2. Technical Overview](#2-technical-overview)
    + [2.1 Target System Requirements](#21-target-system-requirements)
    + [2.2 Tools Used](#22-tools-used)
    + [2.3 Engines & Middleware](#23-engines---middleware)
    + [2.4 File Format](#24-file-format)
    + [2.5 Technical Code](#25-technical-code)
  * [3. Technical Feature](#3-technical-feature)
    + [3.1 Menampilkan jumlah penambahan gold setiap di-tap dalam game](#31-menampilkan-jumlah-penambahan-gold-setiap-di-tap-dalam-game)
    + [3.2 Feature B](#32-feature-b)
  * [4. Technical Design](#4-technical-design)
    + [4.1 System Architecture](#41-system-architecture)
    + [4.2 Class Diagram](#42-class-diagram)
    + [4.3 Database Diagram](#43-database-diagram)
  * [5. Administrative Data](#5-administrative-data)
    + [5.1 Server](#51-server)
    + [5.2 Database](#52-database)
    + [5.3 Other](#53-other)
  * [6. Reusable Codes](#6-reusable-codes)
    + [6.1 Module 1](#61-module-1)
    + [6.2 Module 2](#62-module-2)
  * [7. Other Notes](#7-other-notes)







## 1. Introduction
Game Incremental, yaitu sebuah game dimana player bertujuan untuk mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Dengan menggunakan elemen tap-tap untuk menghasilkan gold yang memperkaya player.
### 1.1 Purpose & Objective
Game Incremental merupakan salah satu game casual yang ditujukan untuk pemain yang sedang menginginkan suatu hiburan disela-sela aktivitasnya. Di dalam game, pemain akan diberikan beberapa elemen resorces yang bisa digunakan untuk mencapai progress tertentu. Elemen-elemen di dalam game yaitu berupa gold, role, dan level role. Jika pemain dapat mengumpulkan gold sebanyak-banyaknya maka pemain dapat mengunlock dan mengupgrade resources yang ada di dalam game yang telah disebutkan sebelumnya sekaligus membuka achievement.
### 1.2 Project Scope
Pada game ini mengimplementasikan fitur-fitur berikut:
- Gold Increment by Tap & Auto
- Unlock and Upgrade Resource (Level and Role)
- Achievement for Unlock and Upgrade Resource
- Local Save User Progress Data
- Cloud Save User Progress Data

## 2. Technical Overview  
### 2.1 Target System Requirements  
**Platform/OS**: Android 4.1 API level 16  
**RAM**: 1GB+  
### 2.2 Tools Used

### 2.3 Engines & Middleware  
Game ini dibuat menggunakan bantuan Unity game engine dengan project template 2D. Dan untuk mengatur sistem collect gold nya menggunakan script singleton untuk memudahkan pembuatan fitur tap dan auto collect didalam game.
### 2.4 File Format

### 2.5 Technical Code
#### 2.5.1 Technical Specification  


## 3. Technical Feature  
### 3.1 Menampilkan Jumlah Penambahan Gold Setiap di-Tap dalam Game
Pada game, kita perlu adanya informasi terkait letak posisi tap dan jumlah gold yang didapatkan dengan cara di-tap.
#### 3.1.1 Implementation 1 - Membuat singleton dalam script game manager
Setiap saat player melakukan tap di TapArea maka script untuk menginstansiasi gameObject TapText akan dibuat otomatis untuk memunculkan informasi penambahan gold.
#### 3.1.2 Implementation 2 - Membuat object secara manual di hierarchy Unity
Dengan membuat gameobject khusus untuk menampilkan informasi penambahan gold melalui hierarchy dan menambahkan script pemanggilan dengan fungsi bool untuk mengaktifkan gameobject tersebut ke setiap gameobject.

#### 3.1.3 Selected Implementation
Kita akan menggunakan implementation 1 yaitu fitur singleton pada script agar lebih simple dan penggunaannya tidak memakan banyak memori yang dapat mempengaruhi performa game nantinya. Selain itu, gameobject akan lebih terorganisir dengan baik.

### 3.2 Menambahkan Unlock & Upgrade Resources
#### 3.2.1 Implementation 1 - Membuat 
#### 3.2.2 Implementation 2 - 
#### 3.2.3 Selected Implementation  

## 4. Technical Design
### 4.1 Class Diagram
### 4.2 Activity Diagram

## 5. Administrative Data
### 5.1 Server
### 5.2 Database
### 5.3 Other

## 6. Reusable Codes
### 6.1 Object Pools Module
#### 6.1.1 Description
Modul ini digunakan untuk mengimplementasikan _object pooling_. _Object pooling_ sendiri adalah attribute yang dapat dipakai untuk menyimpan dan memanggil suatu game object misalnya di dalam game ini game object tap text untuk UI ketika player men-tap area tap untuk mendapatkan gold tambahan maka game object akan dipanggil sampai N (jumlah nilai yang dimasukkan developer) dan jika tidak di-tap maka game object akan disimpan kembali di dalam poolnya.
#### 6.1.2 How to Use
Jika terdapat class yang membutuhkan _object pool_, maka tambahkan class _object pool_ ke attribute class tersebut. Kemudian panggil method GetObject dari class _object pool_ untuk mendapatkan game object yang bersangkutan. Ketika game object selesai digunakan, disable game object tersebut 
lalu panggil method _return object_ dari class _object pool_.

## 7. Other Notes
Implementasi yang belum dapat dikerjakan adalah memodifikasi bagian tap area agar hanya bisa di-tap pada gameobject tertentu. Sistemnya mirip pada game 3D Survival Shooter dengan menggunakan class spawn enemy namun sepertinya developer belum bisa menyesuaikan untuk game incremental ini.