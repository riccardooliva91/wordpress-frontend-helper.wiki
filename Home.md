# Work in progress

## Project description
This WP plugin aims to give a set of useful tools to frontend developers, in order to better manage their work. It is still young and its functionalities are limited. Feedbacks are appreciated!
I will keep this documentation updated as soon as I will eventually release new features.

### The `Wpfh` singleton
Every functionality of this plugin is/will be contained inside a registry-like class, `\Wpfh`. This is a singleton, and this choice was made to prevent other plugins to run the code twice, potentially duplicating any action you will take. This is often the case when you have SEO plugins installed.