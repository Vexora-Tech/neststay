![Node.js Airbnb banner](docs/assets/banner.svg)

![Node.js Airbnb screenshot](docs/assets/screenshot.png)

# neststay — Node.js + Express learning project

An Airbnb-style backend learning project, rebranded as **neststay**, built with Node.js, Express and Tailwind CSS. It demonstrates Express routing, static file serving, form handling and separate user/host route modules — with a polished, fully self-contained UI (no CDN or hotlinked assets).

## Features

- Express server with modular user/host routing
- Landing page with sticky blurred header, hero illustration and honest learning-project copy
- Showcase cards explicitly labelled as not real or bookable listings
- Host "add home" page with split layout, styled form and a live preview card
- Form submission flow with an animated success page
- Custom gradient 404 page
- Compiled Tailwind CSS served locally from `public/output.css`
- `PORT` environment variable support

## Tech stack

- Node.js
- Express
- Body Parser
- HTML
- Tailwind CSS
- Nodemon
- Concurrently

## Getting started

```bash
git clone https://github.com/Vexora-Tech/Node.js-airbnb.git
cd Node.js-airbnb
npm install
npm start
```

Then open `http://localhost:3000`.

For development with CSS watching and automatic server restarts:

```bash
npm run dev
```

To rebuild the CSS once:

```bash
npm run build:css
```

## Project structure

```text
Node.js-airbnb/
├── app.js
├── routes/
│   ├── hostRouter.js
│   └── userRouter.js
├── utils/
│   └── pathUtil.js
├── views/
└── public/
```

## Project status

This is a backend learning project. Submitted homes are not saved yet, and it does not include a database, authentication, stored listings, booking or payments.

## Future improvements

- Store homes in MongoDB
- Add authentication and host dashboards
- Render dynamic listings
- Add booking flow
- Add validation and error handling
- Deploy a live demo

## Author

Built by [Vansh Kumar](https://github.com/Vexora-Tech).
