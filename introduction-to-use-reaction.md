Welcome to the use-reaction! the minimal modulized state framework for React based on pure hooks.

***

## When do you need a framework to manage your react app's sate?
for simple web page or component. of course, I recommend to manage its own state in simple way, so `useState` hook is good enough. and it's true that for bunch of websites, the web app was constituted by individual pages, each page relays rarely on another. I don't think it's necessary to import a state-management framework such as redux .etc. when it comes to share some data between different pages, there's several way to go, for example: localStorage,  save then get cache in memory, or navigate to new router-path together with query/param/path-state;
so, when do you need a framework to manage and share state or data? 
well, I have a principle here:
1. one page was divided into minor components, but most of these components need to read/write shared data.
2. one flow was divided into several steps, but most of these step-page need to read/write shared data.
3. different pages relay on some shared data, eg. app's many page need to read user's info.
if you run into one of or most of the situations above, I think it's time to use framework to get a better develop experience.

***

## What framework do you need?
hmm, there're several well known react state managers, such as:
- `redux` a predictable state container, together with a large ecosystem.
- `mobx` a library that makes state management simple and scalable by transparently applying functional reactive programming. 
- `recoil`, `jotai`, and some others alike.
those libs are very good to speed up develop efficiency.
## Why `use-reaction` ?
you got me, yes, there's a "but" here.
redux, mobx are good but a bit too heavy.
recoil, jotai are much lighter and easier, but a bit too free and open to modity data.
I woke up one day and had a realization: why not bring the modularized concept from traditional software regulations to web application?
once I worked as a game developer years ago, I adopt policies in development:
1. divide the app into multi parts.
2. each parts is a module.
3. modules are relatively independent.
4. different modules can share data, but in a limited way.
according to these thoghts, together with the feature of React, I eventually built this lib : `use-reaction`.

***
## What's the core feature of `use-reaction`
- Pure React `just react hooks` 
- Small Size `100 lines code`
- Small Api `easy to learn`
- modulized `devide your states to business units so easy to manage and keep it safe from one another`
- chrome-dev-tool like redux, there's also a `chrome dev tool to view your module store and action history(in dev mode)`
