Welcome to the use-reaction! the minimal modulized state framework for React based on pure hooks.

***

## When do you need a framework to manage your react app's sate?
for simple web page or component. of course, I recommend to manage its own state in simple way, so `useState` hook is good enough. and it's true that for bunch of websites, the web app was constituted by individual pages, each page relays rarely on another. I don't think it's necessary to import a state-management framework such as redux .etc. when it comes to share some data between different pages, there's several way to go, for example: localStorage,  save then get cache in memory, or navigate to new router-path together with query/param/path-state;
so, when do you need a framework to manage and share state or data? 
well, I have a principle here:
1. one page was divided into minor components, but most of these components need to read/write shared data.
2. one flow was divided into several steps, but most of these step-page need to read/write shared data.
3. different pages relay on some shared data, eg. app's many page need to read user's info.