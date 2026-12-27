# moto-site

A one-page draft website for a motorcycle clothing drop. Static HTML, no build step; photos and products are placeholders and the sign-up form is not connected.

## Status

Draft page built, with a looping hero video. Phone optimization waits for branding and product material.

Brand: ACRID (Instagram @acrid.shop). Live at https://acridshop.com once its DNS at Spaceship points to GitHub Pages (`CNAME` holds the address; Pages from `main`, root). The repo is public: every push to `main` publishes.

## Stack

One `index.html` with inline CSS and JS; fonts and video in `assets/`.

## Commands

Preview: `python -m http.server 8080 --bind 127.0.0.1`
