## What's tyrian

Tyrian is aimed to compile TypeScript to runnable code on JVM (and also web browser). You can program the server-side in TypeScript while using libraries from [Maven](https://maven.apache.org/) and [NPM](https://www.npmjs.com/) together.

To make it clear, I'd like to quote from [sparkjava.com](http://sparkjava.com/):

> Lately, a lot of server-side web development has been taken over by NodeJS, but a growing number of NodeJS developers are using TypeScript and other statically typed languages that compile to JavaScript. Why not go all the way and use <ins>a language that was actually designed with types</ins>, and intended to run on the server-side? You also get all the <ins>benefits of running your application on the JVM</ins>, where libraries aren’t deprecated every day.

Here is what tyrian can offer: you can have TypeScript for the server-side (like [deno](https://github.com/denoland/deno)) and run it on the JVM.

## IDE Autocompletion

Tyrian can generate TypeScript definitions for Maven dependencies so that you can enable the autocomplete feature in IDE.

![autocomplete](https://user-images.githubusercontent.com/1676756/216831090-60788153-656c-4c5c-a9c0-01adbd79cf63.gif)