Juno
========
Juno is a utility library designed to simplify common tasks in Java and Android development. It provides a set of helpful methods for data conversion, string manipulation, collections handling, file I/O, and more.

## Installation

To include Juno in your project using Gradle, add the following dependency:
```
dependencies {
  implementation 'com.github.jesusbmx:juno:1.0.9'
}
```

Alternatively, you can download the JAR file directly from [JitPack](https://jitpack.io/#jesusbmx/juno):

Download [juno.jar](https://jitpack.io/com/github/jesusbmx/juno/1.0.9/juno-1.0.9.jar)

## Requirements

- **Java 8 or newer.** Since 1.0.9 the library is compiled for Java 8 (bytecode level 52). Version 1.0.8 and earlier targeted Java 7.
- **Android:** Android Gradle Plugin 3.0 or newer (Java 8 bytecode support).

## What's new in 1.0.9

- The minimum Java version is now **8** (it was 7).
- Stable **module name** for the Java module system (JPMS): `Automatic-Module-Name: juno`. It no longer depends on the JAR file name, so IDEs such as NetBeans (macOS, Windows, Linux) resolve it consistently. See [Java modules](#java-modules-jpms).

## Java modules (JPMS)

The JAR declares the automatic module name **`juno`**.

- **Project without `module-info.java`** (or source level 8): nothing changes, use the JAR from the classpath as always.
- **Project with `module-info.java`** (source level 9 or higher): a JAR on the classpath is **not visible** to your module. Add it to the **module path** (NetBeans: *Project Properties → Libraries → Modulepath*; Maven and Gradle do this for you) and declare it:

```java
module your.app {
  requires juno;
}
```


## Documentation

### Convert
```java
int i = Convert.toInt("1", -1); // 1
float f = Convert.toFloat("1.1"); // 1.1f
double d = Convert.toDouble("2.2"); // 2.2d
double l = Convert.toLong("1000"); // 1000L
String str = Convert.toString(f, ""); // "1.1"
boolean bool = Convert.toBool("true"); // true
```

### Base64
Encoding and decoding in Base64:
```java
String encodeBase64 = Convert.toBase64("Hello world");
System.out.println(encodeBase64); // SGVsbG8gd29ybGQ=
```

```java
String decodeBase64 = Convert.fromBase64(encodeBase64);
System.out.println(decodeBase64); // Hello world
```

### Strings
Validate if a string is empty:
```java
String txt = null;
if (Strings.isEmpty(txt)) {
  System.out.println("txt is empty");
}
```
    
Assign default value if null:
```java
txt = Validate.ifNull(txt, "Hello world");
System.out.printf("txt = '%s'\n", txt); // txt = 'hello world'
```

Abbreviate a string:
```java
txt = Strings.abbreviate(txt, 7);
System.out.printf("txt = '%s'\n", txt); // txt = 'hello...'
```

Trim and capitalize a string:
```java
String name = "jesus   ";
name = Strings.trim(name);
name = Strings.capitalize(name);
System.out.printf("name = '%s'\n", name);  // name = 'John'
```

Get a substring between two characters:
```java
System.out.println(Strings.subStr("[Hello world]", "[", "]")); // Hello world
```

### Numbers
Validate if a value is numeric and convert it:
```java
String number = "-892768237.50";
if (Numbers.isNumber(number)) {
  System.out.printf("'%f' is number\n", Convert.toDouble(number)); // '-892768237.500000' is number
} else {
  System.out.printf("'%s' not is number\n", number);
}
```

Convert numeric strings to integers and floats:
```java   
String str = "10.80";

int i = Convert.toInt(str);
System.out.printf("i = '%d'\n", i); // i = '10'

float f = Convert.toFloat(str);
System.out.printf("f = '%f'\n", f); // f = '10.800000'
```

Round a number to a specified number of decimal places:
```java
double round = Numbers.roundAvoid(948.856099955012, 2);
System.out.println(round); // 948.86
```


### Lists, Arrays
```java
List<String> strList = Lists.listOf("1", "2", "3", "7", "9");
List<Integer> intList = Lists.map(strList, (String it) -> Convert.toInt(it) );

if (Lists.hasIndex(strList, 2)) {
    System.out.printf("list[2] = '%s'\n", strList.get(2)); // list[2] = '3'
}

if (Lists.isEmpty(strList)) {
    System.out.println("list is empty");
}

System.out.println(Lists.getValueOrDefault(strList, 50, "defaultVal")); // defaultVal

System.out.println(Strings.join(strList)); // 1,2,3,7,9
System.out.println(Strings.join(strList, (element) -> "\"" + element.toString() + "\"" )); // "1","2","3","7","9"

boolean some = Lists.some(strList, (element) -> element.equals("7") );
System.out.println(some); // true

boolean every = Lists.every(intList, (element) -> element % 2 == 0 );
System.out.println(every); // false

String find = Lists.find(strList, (element) -> element.equals("9") );
System.out.println(find); // 9

List<Integer> filter = Lists.filter(intList, (element) -> element > 5 );
System.out.println(Strings.join(filter, ",")); // 7,9

List<String> fill = Lists.fill(strList, "z");
System.out.println(Strings.join(fill, ",")); // z,z,z,z,z
```


### Maps
Create and manipulate maps:
```java
final Map<String, Integer> map = Maps.of(
    "one", 1, 
    "two", 2, 
    "three", 3
);

System.out.println(map); // {one=1, two=2, three=3}
System.out.println(Maps.getValueOrDefault(map, "one", -1)); // 1

Map<Integer, String> convertedMap2 = Maps.convert(
    map,
    entry -> entry.getValue(),
    entry -> entry.getKey() + "-" + entry.getValue()
);
System.out.println(convertedMap2); // {1=one-1, 2=two-2, 3=three-3}
```

Get values from a map with default values:
```java
int intValue = Maps.getInt(map, "one", 0);
System.out.println(intValue); // 1

float floatValue = Maps.getFloat(map, "nonexistentKey", 0.0f);
System.out.println(floatValue); // 0.0

double doubleValue = Maps.getDouble(map, "two", 2.5);
System.out.println(doubleValue); // 2.0

boolean boolValue = Maps.getBoolean(map, "nonexistentKey", false);
System.out.println(boolValue); // false

```

### Date
```java
String sDate = "2023-04-30 19:10:02";
        
Calendar date = Dates.parseCalendar(sDate, "yyyy-MM-dd");
System.out.println(Dates.dateTimeFormat(date)); // 2023-04-30 00:00:00

Date dateTime = Dates.parseDate(sDate, "yyyy-MM-dd HH:mm:ss");
System.out.println(Dates.dateTimeFormat(dateTime)); // 2023-04-30 19:10:02


System.out.println(Dates.dateFormat(new Date())); // 2023-05-03
System.out.println(Dates.dateTimeFormat(new Date())); // 2023-05-03 12:31:47
System.out.println(Dates.format("yyyy-MM-dd HH:mm:ss", new Date())); // 2023-05-03 12:31:47


Calendar cDate = Dates.calendarWithoutTime(); // get date without time
System.out.println(Dates.dateTimeFormat(cDate)); // 2023-05-03 00:00:00

Calendar cDateTime = Dates.calendarWithTime(); // get date and time
System.out.println(Dates.dateTimeFormat(cDateTime)); // 2023-05-03 12:31:47

/*Date date_iso_8601 = Dates.parseDate("2023-06-20T19:18:11.000Z", 
                "yyyy-MM-dd'T'HH:mm:ss.SSSXXX");*/
Date date_iso_8601 = Dates.parseIso8601Compat("2023-06-20T19:18:11.000Z");

System.out.println(Dates.dateTimeFormat(date_iso_8601)); // 2023-06-20 13:18:11
```


### Async / Sync

Defining a task
```java
Task<String> read(final File file) {
  return new AsyncTask<>(() -> {
    //throw new Exception("error");
    return Files.readString(file);
  });
}
```

Run tasks asynchronously

It runs in the background and reports the result via callbacks:

```java
File file = new File("/home/user/a.txt");

read(file).async(
  (String result) -> {
    System.out.println(result);
  }, 
  (Exception error) -> {
    System.err.println(error);
  }
);
```

Run tasks synchronously

It runs in a blocking manner and returns the result directly or throws an exception:

```java
try {
  File file = new File("/home/user/a.txt");

  String result = read(file).sync();
  System.out.println(result);

} catch(Exception error) {
  System.err.println(error);
}
```

### Async Sender

AsyncSender allows you to implement a task by manually resolving or rejecting its result:

```java
Task<String> read(final File file) {
  return new AsyncSender<>((sender) -> {
    //sender.reject(throw new Exception("error"));
    String result = Files.readString(file);
    sender.resolve(result);
  });
}
```

### Abstract Async
```java
Task<String> read(final File file) {
  return new AbstractTask<String>() {
    @Override
    public String call() throws Exception {
      //throw new Exception("error");
      return Files.readString(file);
    }
 };
}
```


### EventManager
```java
EventManager receiver = EventManager.get("MyHandler");
receiver.on("log", (EventMessage<String> evt) -> {
    System.out.println(evt.getValue());
});

EventManager sender = EventManager.get("MyHandler");
sender.send("log", "Hola mundo");
```

```java
EventManager receiver = EventManager.get("MyHandler");
receiver.once("status", (EventMessage<Integer> evt) -> {
    System.out.println(evt.getValue());
});

EventManager sender = EventManager.get("MyHandler");
sender.send("status", 200);
```

### Timers
`setTimeout` / `setInterval` al estilo JavaScript:
```java
Timers.Timeout timeout = Timers.setTimeout(() -> {
    System.out.println("Hola mundo");
}, 1000);

Timers.clearTimeout(timeout); // cancela el timeout si aun no se ejecuto
```

```java
final Timers.Timeout interval = Timers.setInterval(() -> {
    System.out.println("tick");
}, 500);

Timers.setTimeout(() -> {
    Timers.clearInterval(interval); // detiene el intervalo
}, 3000);
```

### Paths
```java
String basePath = "/home";

System.out.println(Paths.join('/', Arrays.of(
    basePath, "User/Desktop", "file.txt"
))); // /home/User/Desktop/file.txt

basePath = "/home/User/Documents/";

System.out.println(Paths.join('/', Arrays.of(
    basePath, "file.txt"
))); // /home/User/Documents/file.txt

basePath = "/home/User";

System.out.println(Paths.join('/', Arrays.of(
    basePath, "Downloads", "file.txt"
))); // /home/User/Downloads/file.txt

System.out.println(Paths.join('/', Arrays.of(
    "/home", "User2", "Downloads", "file.txt"
))); // /home/User2/Downloads/file.txt

System.out.println(Paths.join('/', Arrays.of(
    "/home", "User2", "Downloads"
))); // /home/User2/Downloads
```

### IO
```java
String path = "/etc/hola.txt";
File f = new File(path);

Files.write(f, "Hola mundo\n", /*append*/true, "UTF-8");

String str = Files.readString(f);
System.out.println(str);

System.out.printf("parent: %s\n", Files.getParent(path));
System.out.printf("name: %s\n", Files.getName(path));
System.out.printf("extension: %s\n", Files.getExtension(path));
System.out.printf("base name: %s\n", Files.getBaseName(path));
```

```markdown
> Hola mundo
>
> parent: /etc/
> name: hola.txt
> extension: txt
> base name: hola
```

Read bytes.
```java
byte[] bytes = Files.readByteArray(new File("/etc/hola.txt"));
```

Copy
```java
Files.copy("/etc/hola.txt", "/etc/hola-copy.txt");
```

```java
FileInputStream in = null;
FileOutputStream out = null;
try {
  in = new FileInputStream("/etc/hola.txt");
  out = new FileOutputStream("/etc/hola-copy.txt");
  Files.copy(in, out);

} finally {
  Files.closeQuietly(in);
  Files.closeQuietly(out);
}
```

### Validate
```java

String a = null;
String b = "b";
System.out.println(Validate.eq(a, b));
System.out.println(Validate.isNull(null));
System.out.println(Validate.isNotNull(null));
```

```markdown
> false
> true
> false
```

License
=======

    Copyright 2018 juno, Inc.

    Licensed under the Apache License, Version 2.0 (the "License");
    you may not use this file except in compliance with the License.
    You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing, software
    distributed under the License is distributed on an "AS IS" BASIS,
    WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
    See the License for the specific language governing permissions and
    limitations under the License.

