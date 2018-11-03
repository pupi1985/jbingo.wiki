#### Translate

If you are interested in translating the UI or the number names to your language just look in to the `resources` directory. You will find the some `*.properties` files in it. They contain all the texts used in the application.

You can add files specific to your locale. For example, for French, you can create the file `messages_fr.properties` and whenever jBingo executes in an environment with the French locale it will be selected automatically. If jBingo can't find a file that matches the environment's locale it will fallback to the `messages.properties` file.

So you can either delete everything and just edit `messages.properties` to have support to only one language or add the specific locales you want to support. Note countries are also supported, e.g., `messages_es_SP.properties` and `messages_es_AR.properties`.

