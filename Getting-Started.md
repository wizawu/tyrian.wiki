Let's build a simple HTTP service, which returns colorful text.

1. Install tyrian.

    ```sh
    npm install -g tyrian
    ```

    Make sure you have `npm` and `gradle` installed as well. Moreover, you should download and extract one of the following JDK:
    * OpenJDK == 11
    * GraalVM >= 20 (Java 11 based)

2. Initialize an empty project.

    ```sh
    mkdir /tmp/app
    cd /tmp/app
    tyrian init
    ```

    You can find `.env`, `package.json` and `tsconfig.json` created under the current directory. Then modify `dependencies` and `mvnDependencies` in `package.json`.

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

2. Create `main.ts`.

    ```ts
    import { green } from "ansi-styles"
    const { App, On } = org.rapidoid.setup

    App.run(["on.port=8080"])
    On.get("/").plain(`${green.open}Hello${green.close}\n`)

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