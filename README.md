# Budget Trip Finder

A Chrome extension that helps solo travelers plan budget trips by comparing
capsule hotels, hostels and local transit against standard hotels and
high-speed rail.

## Features
- Filter stays by type and sort by price
- Savings badges versus the average hotel
- Transit comparison with the money-vs-time tradeoff
- Trip planner: budget plan vs comfort plan, with a stay-type preference

## Status
Prototype. Prices are **mock data** (see `MOCK_HOTELS` and `MOCK_TRANSIT`
in `popup.js`). Wiring up a live hotel or transit API is the next milestone.

## Run locally
1. Open `chrome://extensions` and enable Developer mode
2. Click "Load unpacked" and select this folder

## Tech
Manifest V3, vanilla JavaScript, `chrome.storage`.