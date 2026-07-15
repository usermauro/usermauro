```js
class Me {
    construct() {
        this.username = "usermauro";
        this.pronouns = "he/him";
        this.country = "Argentina";
        this.contact = "mauroncioci@gmail.com";

        this.skills = [];
        this.achievements = [];
    }

    learn(skill) {
        this.skills.push(skill);
    }

    unlock(achievement) {
        this.achievements.push(achievement);
    }
}

const me = new Me();

// engineering
me.learn("Keeping production systems healthy");
me.learn("Leading technical migrations");
me.learn("Developer experience");
me.learn("Reducing technical debt");

// core expertise
me.learn("Mobile engineering (React Native)");
me.learn("Android & iOS ecosystem");
me.learn("Release engineering");

// infrastructure
me.learn("AWS, Linux, Docker & CI/CD");

// additional experience
me.learn("Web development (React, Astro)");
me.learn("Backend development (Node.js)");

// game development (hobby)
me.learn("Unity + Netcode");
me.learn("Real-time networking");

// hidden achievements
me.unlock("Have you tried turning it off and on again?");
me.unlock("Fixed production on Friday");
me.unlock("Survived multiple RN upgrades (Fabric architecture included)");
me.unlock("Debugged without AI");
me.unlock("It was the cache");
me.unlock("Keeping production boring");
```
