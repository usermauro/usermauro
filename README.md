```js
class Me {
    construct() {
        this.username = "usermauro";
        this.pronouns = "he/him";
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

// agents
me.learn("Running agents in Cursor & Claude");
me.learn("Building and configuring Grok bots");
me.learn("MCP across metrics, mail & Drive");

// core expertise
me.learn("Android & iOS ecosystem");
me.learn("AWS, Linux, Docker & CI/CD");
me.learn("Web development");
me.learn("Backend development");

// additional experience
me.learn("Game development with Unity");
me.learn("Real-time networking");

// hidden achievements
me.unlock("Have you tried turning it off and on again?");
me.unlock("Fixed production on Friday");
me.unlock("Survived multiple RN upgrades (Fabric architecture included)");
me.unlock("Debugged without AI");
me.unlock("It was the cache");
me.unlock("Keeping production boring");
```
