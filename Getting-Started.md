Let's build a simple HTTP service, which returns colorful text.

1. Install tyrian.

```sh
npm install -g tyrian
```

Make sure you have `JDK`(from 8 to 14) and `gradle`(6 and upper) installed as well. 

2. Initialize an empty project.

```sh
mkdir /tmp/app
cd /tmp/app
tyrian init
```

You can find `package.json` and `tsconfig.json` created under the current directory. Then modify `dependencies` and `mvnDependencies` in `package.json`.

```json
{
  "dependencies": {
    "ansi-styles": "^5.1.0"
  },
  "mvnDependencies": {
    "org.rapidoid:rapidoid-http-server": "5.5.5"
  }
}
```

2. Install dependencies.

```
tyrian install
```

You can find Maven dependencies installed in `lib` and NPM dependencies installed in `node_modules`.

3. Modify `main.ts`.

```ts
import { blue, green, red } from "ansi-styles"
const { App, On } = org.rapidoid.setup

App.run(["on.port=8080"])
On.get("/blue").plain(`${blue.open}Hello${blue.close}\n`)
On.get("/green").plain(`${green.open}Hello${green.close}\n`)
On.get("/red").plain(`${red.open}Hello${red.close}\n`)

java.lang.Thread.sleep(3600 * 1000)
```

3. Build and run

    ```
    tyrian build main.ts
    tyrian run main.js
    ```

    You can test it in the command line.

    ```sh
    curl http://127.0.0.1:8080/
    ```