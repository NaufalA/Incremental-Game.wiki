Version history could be found [here](https://github.com/NaufalA/Incremental-Game/wiki/Technical-Design-Document/_history) ↑↑↑

# Introduction
Sesuai namanya,ini adalah game incremental dimana pemain melakukan tap berulang-ulang untuk mengumpulkan gold, gold kemudian bisa digunakan untuk membeli resource baru atau meningkatkan resource yang sudah ada untuk meningkatkan gold yang terkumpul per tap.

## Purpose & Objective
Incremental Game ini ditujukan untuk dimainkan untuk mengisi waktu luang atau menambah hal untuk dipikirkan dalam tumpukan multitask pemain.
Tujuan utama memainkan game ini adalah mengumpulkan gold sebanyak banyak nya, membuka dan meningkatkan resource setinggi-tinggi nya, dan membuka semua achievement.

## Project Scope
Di dalam game ini diimplementasika fitur-fitur berikut:
- Gold auto collection
- Resource unlock & upgrade
- Static game object animation
- Object pooling system untuk tap feedback
- Achievement system


# Technical Overview

## Target System Requirements
**Platform/OS**: Android 4.1 API 16

## Tools Used
| User       | Tool                   | Version            |
|------------|------------------------|--------------------|
| Programmer | Unity Editor           | version 2018.3.3f1 |
| Programmer | Android SDK            | Platform API 26    |
| Programmer | Firebase Storage SDK   | version 8.3.0      |
| Programmer | Firebase Analytics SDK | version 8.3.0      |

## Engines & Middlewares
Game ini akan dibuat dengan menggunakan Unity2D game engine. Physics dalam game pun akan
menggunakan fitur Physics2D dari Unity untuk mempermudah pengerjaan.

## Technical Code
### Tecnical Specification
|                      |         |
|----------------------|---------|
| Platform             | Android |
| Programming language | C#      |

# Technical Feature
## Tap collection
## Passive/auto collection
## Resource unlocking & upgrade
## Achievement

# Technical Design
## Class Diagram
![Class Diagram](https://drive.google.com/uc?export=view&id=1mxJFwwP50ZdexAakkihrd_oup_e32Woh)

## Activity Diagram
![Activity Diagram](https://drive.google.com/uc?export=view&id=1EtcyS9_PBH2svvBE5xIS4xvYJAX6fIeX)

# Administrative Data
## Firebase
| Item           | Value                                 | Note |
|----------------|---------------------------------------|------|
| Project Number | 609829540925                          |      |
| Project ID     | si-incremental-game-40b42             |      |
| Storage Bucket | si-incremental-game-40b42.appspot.com |      |

## Client Data
| Item          | Value                       | Note                                                |
|---------------|-----------------------------|-----------------------------------------------------|
| Package Name  | com.naufala.incrementalgame | app package that appears on device's Android folder |
| Mobile App ID | 1:609829540925:android:cba1ce384c0b6ddb300654 |                                   |

# Reusable Codes


# Other Notes

