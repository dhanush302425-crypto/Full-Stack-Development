# Day 2 – Installing Full Stack Development Tools

**Date:** 14/12/2026

## Objective

Today, I worked on setting up the main tools used in full-stack web development:

- Node.js
- Angular
- React
- Express.js
- MongoDB

## 1. Installing Node.js

Node.js allows JavaScript to run outside the web browser. It is commonly used to build the backend of web applications.

After installing Node.js, I checked the installation in the VS Code terminal using:

```bash
node -v
npm -v
```

The commands display the installed Node.js and npm versions.

## 2. Installing Angular

Angular is a frontend framework used to build web applications.

I used npm to install the Angular command-line tools:

```bash
npm install -g @angular/cli
```

To check the Angular CLI installation:

```bash
ng version
```

## 3. Setting Up React

React is a JavaScript library used to build user interfaces.

I learned that a React project can be created using Vite:

```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
npm run dev
```

## 4. Installing Express.js

Express.js is a backend framework for Node.js. It helps create web servers and APIs.

For a project, I can install Express using:

```bash
mkdir express-app
cd express-app
npm init -y
npm install express
```

## 5. Installing MongoDB

MongoDB is a NoSQL database that stores information in flexible, document-based records.

I tried to download MongoDB for my computer, but I faced a problem during the download. I could not find the Windows installer option I expected, and the download page appeared to show Linux and TGZ options. This made it difficult to choose the correct package for Windows.

I learned that MongoDB Community Server and MongoDB Shell (mongosh) are separate tools. The shell is used to interact with MongoDB, while the database server runs the MongoDB service.

**Problem faced:** I had difficulty finding and downloading the correct MongoDB Community Server installer for Windows.

**Learning:** I need to make sure I select the Windows version and the correct installer package for my system. Installing mongosh alone does not install the MongoDB database server.

## What I Learned Today

1. Node.js provides a runtime for JavaScript outside the browser.
2. npm helps install JavaScript packages and development tools.
3. Angular and React are used to build frontend applications.
4. Express.js helps build backend servers and APIs.
5. MongoDB is a document-oriented NoSQL database.
6. Different tools have different installation requirements, so choosing the correct operating-system package is important.

## Conclusion

Today, I learned about the installation and purpose of the main tools used in full-stack development. I was able to explore Node.js, Angular, React, and Express.js. I faced a difficulty while downloading MongoDB because I could not find the expected Windows installer. I will continue working on the MongoDB setup and practise using these tools in upcoming sessions.
