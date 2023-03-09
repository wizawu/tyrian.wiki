Let's build a simple HTTP service, which returns colorful text.

1. Install tyrian.

```sh
npm install -g tyrian
```

Make sure you have JDK (from 8 to 14) and [gradle](https://gradle.org/install/) (6 or upper) installed as well. 

2. Initialize an empty project.

```sh
mkdir /tmp/app && cd /tmp/app
tyrian init
```

You can find `package.json` and `tsconfig.json` created under the current directory. Then modify `dependencies` and `mvnDependencies` in `package.json`.

```json
{
  "dependencies": {
    "ansicolor": "^1.1.100",
    "core-js": "^3.27.2"
  },
  "mvnDependencies": {
    "com.sparkjava:spark-core": "2.5.5",
    "org.slf4j:slf4j-simple": "1.7.21"
  }
}
```

2. Install dependencies.

```
tyrian install
```

You can find Maven dependencies installed in `lib` and NPM dependencies installed in `node_modules`.

3. Modify `src/main.ts`.

```ts
import "core-js/es/object"
import * as colors from "ansicolor"

const Spark = spark.Spark

Spark.get("/:color", (req, _) => {
  const key = String(req.params(":color"))
  const color = colors[key]
  return color("Hello\n")
})
```

4. Build and run

```
tyrian build main.ts
tyrian run main.js
```

You can test it in the command line.

```sh
curl http://127.0.0.1:4567/blue
curl http://127.0.0.1:4567/green
curl http://127.0.0.1:4567/red
```