# Dependency injection in plain Java

A small demo of the idea behind Spring: a class should not create the things it depends on. They are handed to it.

`car` needs an `engine`, but it only knows the interface. The engine is passed in through a setter, so you can swap it without changing `car`.

```java
car carobj = new car();
carobj.setEngineref(new hydrogenengine()); // or petrolengine, or dieselengine
carobj.drive();
```

```
hydrogen engine
setterDI.car started and running
```

| File | Role |
|---|---|
| `engine.java` | The interface |
| `petrolengine.java`, `dieselengine.java`, `hydrogenengine.java` | Three engines that can be swapped |
| `car.java` | Gets an engine through `setEngineref` |
| `testclass.java` | Puts them together |

## Run it

You need a JDK (8 or newer).

```bash
javac -d out src/*.java
java -cp out testclass
```
