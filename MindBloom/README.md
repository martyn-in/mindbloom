# MindBloom — Mental Wellness & Mood Journal

A Java-based hackathon prototype for mood check-ins, journaling and self-reflection.

## Technology
- Java 21, JDK HTTP Server (`com.sun.net.httpserver`)
- Server-rendered HTML and CSS, no JavaScript or external AI API
- Session-based in-memory storage (no database or account authentication)

## Features
- Eight moods and contributing factors
- Create, edit and delete journal entries
- Weekly mood distribution and monthly calendar
- Java keyword matching and reflection insights (not a clinical assessment)
- Wellness activities, support resources and privacy settings

## Run locally
Requires JDK 21 or newer. From the repository root:

```sh
javac -encoding UTF-8 -d build src/MindBloom.java
java -cp build MindBloom
```

Open http://localhost:8080 in a browser. All data is temporary. Do not use this prototype for sensitive information.

## Source code
`src/MindBloom.java` contains the HTTP server, routing, session storage, mood analytics, sentiment matching, HTML templates and CSS.

## Docker / Render deployment
The included Dockerfile builds and starts the Java server in public demonstration mode. Public demo mode replaces journal text with fictional reflections. Select Docker and a free web service on Render, using the Git repository as the source. Render supplies PORT. This is a prototype, not a production mental health service.

## Limitations
No persistent database, clinical diagnosis, external AI, or user authentication. Keyword matching cannot reliably interpret emotion or context.
