# Welcome to the GildedRose-Refactoring-Kata 教案部分!



## 第1步：讲解题目



## 第2步：建立Baseline

1. 将`System.out` 提取出来；

使用 `option + cmd + v` 提取变量；



```java
public static void main(String[] args) {
        PrintStream printStream = System.out;
        printStream.println("OMGHAI!");

        Item[] items = new Item[] {
...
```

2. 将 `System.out` 的内容通过 `ByteArrayOutputSteam()` 流打印出来；



```java
public static void main(String[] args) {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        PrintStream printStream = new PrintStream(out);
        printStream.println("OMGHAI!");

        Item[] items = new Item[] {
```

在 `main` 函数结尾处将 `out ` 打印出来。

```java
        String baseline = out.toString();
        System.out.println(baseline);
    }
```

到目前为止，输出和之前没有改动一样。

3. 现在进行第一次重构，将`main` 函数的冗长代码提炼 `getBaseline` 函数。

选中代码部分，使用 `option + cmd+m` 提炼函数，注意去掉 args 参数。

```java
public static void main(String[] args) {
        String baseline = getBaseline();
        System.out.println(baseline);
    }

    private static String getBaseline() {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        PrintStream printStream = new PrintStream(out);
        printStream.println("OMGHAI!");
...
```



## 第3步：创建安全网

1. 复制输出的文本；

2. 在 test 目录创建 baseline.txt 文件；

<img src="https://p.ipic.vip/em2ukl.png" title="" alt="" width="368">



3. 在 test 创建 `GildedRoseSafetyNet` 测试类，编写安全网代码；

`Files.readAllBytes` 读取文件，转成 Bytes，在`baseline.txt` 文件「右键」复制路径；

```java
public class GildedRoseSafetyNet {

    @Test
    void getBaselineAlwaysEquals() throws IOException {
        String baseline = TextTestFixture.getBaseline().trim();

        byte[] bytes = Files.readAllBytes(Paths.get("src/test/baseline.txt"));
        String expectedBaseline = new String(bytes).trim();

        assertEquals(expectedBaseline, baseline);
    }
}
```



运行所有的测试，并尝试修改/删除代码验证安全网是否有效。



## 从简单的问题开始入手

很多同学在看到一段代码之后，总会直接陷入细节，会想很多，往往导致施法前摇特别长。但是我们可以从对简单的地方开始入手。

代码中有很多的 `items[i]` ，并且在 for 循环上有一个警告，我们来点一下。

![](https://p.ipic.vip/8e7vik.png)
