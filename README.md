# Velvora Orders Tracker

A standalone, responsive order dashboard for manually recording Velvora orders
and tracking fulfillment.

## Features

- Add orders from a pasted WhatsApp order message or enter them manually.
- Track orders through New, Confirmed, Shipped, Delivered, and Returned.
- Review order totals, revenue, fulfillment rates, and order sources.
- Export a tab-separated view for Excel and copy or restore a JSON backup.
- Load synthetic demo orders to explore the dashboard.

## Run locally

Open `index.html` in a browser. Orders are stored in that browser's local
storage on the current device. They are not synced to a server. Use the
backup/restore controls to move data between devices.

The demo data is synthetic. Do not commit real customer names, phone numbers,
addresses, or sales records.
