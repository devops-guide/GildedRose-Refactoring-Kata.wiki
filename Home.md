# Welcome to the GildedRose-Refactoring-Kata 教案部分!



## 第1步：讲解题目

简单看一下题目

* 与需求没什么关系；

* 面向过程的，而不是面向对象的；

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



## 第4步：从简单的问题开始入手

很多同学在看到一段代码之后，总会直接陷入细节，会想很多，往往导致施法前摇特别长。但是我们可以从对简单的地方开始入手。

1. 先从警告开始

`GildedRose` 代码中有很多的 `items[i]` ，并且在 for 循环上有一个警告，我们来点一下。

<img src="https://p.ipic.vip/8e7vik.png" title="" alt="" width="431">



2. 找到重复很多的代码

代码中有很多 `item.name.equals("Backstage passes to a TAFKAL80ETC concert")` 重复的代码

```java
for (Item item : items) {
            if (!item.name.equals("Aged Brie")
                && !item.name.equals("Backstage passes to a TAFKAL80ETC concert")) {
                if (item.quality > 0) {
                    if (!item.name.equals("Sulfuras, Hand of Ragnaros")) {
                        item.quality = item.quality - 1;
                    }
                }
            } else {
        
```

我们使用快捷键 `option + cmd+ m` 提取函数，记得重构完后运行测试。



3. 重构 for 循环

for



4. 移动函数

当一个函数出现两个`.`的时候通常就是一个坏味道，意味着违反了迪米特法则。意味着这个方法不应该在这个类中。

```java
private boolean isBackstage(Item item) {
    return item.name.equals("Backstage passes to a TAFKAL80ETC concert");
}
```

使用快捷键 `F6` 来移动到 `Item` 中。

其他的判断是什么类型商品的代码以此类推，再运行测试。

> 💡重构不是集中一段时间来做代码调整，调整过程程序是不可用的，重构就是如此小步小步的，随时开始、随时停止。如果我今天只有10分钟时间，那么我们就可以用10分钟时间来做一下重构。



## 第5步：边重构边增加测试

刚刚提到迪米特法则，我们看看这个 `updateQuality` 这里做了什么呢？每过一天就是对商品价值进行刷新，循环中都是对`Item` 进行处理，那么意味着循环中的所有内容可以放到 `Item` 中。



1. 老规矩 `option + cmd + m` 抽函数，然后再 `F6` 移动到 `Item` 中，运行测试。

```java
public void updateQuality() {
   for (Item item : items) {
       item.passOneDay();
   }
}
```

这回代码清爽多了。



2. 从最简单的代码开始

这段代码是指，每过一天就更新一下保质期，我们把这部分提取成一个新函数，叫更新保质期；

```java
if (!isSulfuras()) {
    sellIn = sellIn - 1;
}
```



3. 将重构出来的函数增加测试

保质期的函数存在一定逻辑，我们为它补充单元测试；

使用 `cmd + n` 创建测试类

```java
@Test
void testUpdateSulfurasSellIn() {
    Item item = new Item("Sulfuras, Hand of Ragnaros", 0, 80);
    item.passOneDay();
    assertEquals(0, item.sellIn);
    assertEquals(80, item.quality);
}
```

* 传奇商品

* 传奇商品的边界值，比如小于0，价值是否变化

* 非传奇商品

继续重构，补充已过期商品的测试

* 已过期的商品...



## 第6步：面向对象重构

每个`Item` 构造函数都要传入很多重复的字符串来证明是什么类型的商品，很容易传错。这个时候应该创建子类。

1. 创建子类

直接在调用的`TextTestFixture`使用的地方 `new Sulfuras` ，📢 注意选择包、类的位置。



```java
Item[] items = new Item[] {
    new Item("+5 Dexterity Vest", 10, 20), //
    new AgedBrie( 2, 0), //
    new Item("Elixir of the Mongoose", 5, 7), //
    new Sulfuras(0, 80), //
    new Sulfuras( -1, 80),
    new BackstagePass(15, 20),
    new BackstagePass(10, 49),
    new BackstagePass( 5, 49),
    // this conjured item does not work properly yet
    new Item("Conjured Mana Cake", 3, 6) };

GildedRose app = new GildedRose(items);
```

2. 重写父类判断方法

重构子类有什么用呢？ `Item` 中的很多判断商品类型就可以修改了，在默认的 `Item` 中都应该是`false`， 只有在对应子类中是 `true`。 **可以在父类中直接根据提示(option + Enter)重写**。

<img src="https://p.ipic.vip/bc97ff.png" title="" alt="" width="444">



3. 重写父类判断处，移动到子类

在`Item` 找到最简单的地方，判断传奇商品保质期递减，这个方法可以再子类中重写，并运行测试。

> 💡**为了保证空子类方法不被删掉，我们通常会增加单元测试来保障。在前面我们已经写过单元测试，那么我们把子类的空方法删掉再验证一次。**

```java
protected void updateSellIn() {
    if (!isSulfuras()) {
        sellIn = sellIn - 1;
    }
}
```

to:

```java
protected void updateSellIn() {
    sellIn = sellIn - 1;
}
```



4. 使用短路语句来重构 if 条件

在 `updateQualityAfterExpired()` 函数中，来看看 Idea的提示。

![](https://p.ipic.vip/mvmxu6.png)

再用 `return` 整理一下；

```java
private void updateQualityAfterExpired() {
    if (isAgedBrie()) {
        if (quality < 50) {
            quality = quality + 1;
        }
        return ;
    }
    if (isBackstage()) {
        quality = 0;
        return ;
    }
    if (quality > 0) {
        if (!isSulfuras()) {
            quality = quality - 1;
        }
    }
}
```

运行测试。

5.  将逻辑移动到子类

修改类修饰为 protected



```

```
