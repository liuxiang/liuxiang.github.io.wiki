- [来由](#--)
- [有办法](#---)
  * [覆盖jdk-class](#--jdk-class)
- [方法作用](#----)
- [风险](#--)

# 来由

线上环境遇到线程池过载,从现有的线程堆栈中无法分析出线程本身由何处生成,问题一时无法方向. 试想如能重写jdk-class在线程创建的入口,打印上层引用的代码行来,这样就能知道无故出现的线程是怎么发生的.

# 有办法
> Java编译的寻址优先设置 `-Xbootclasspath/p`

- `-Xbootclasspath`:      完全`替换`基本的 Java class 搜索路径（不常用）
- `-Xbootclasspath/p`:  将classpath添加在核心class搜索路径`前面`（`就是它`）
- `-Xbootclasspath/a`:  将classpath添加在核心class搜索路径`后面` （常用）

## 覆盖jdk-class

- 1.增加`priorityLoader`工程Mudule,这样方便输出独立jar,好配合启动命令中指定

![](https://ll-blog.oss-cn-hangzhou.aliyuncs.com/20210420170916.png)

- 2.按所需覆盖的目标class,完整建立package路径及类名. 必须一致才能满足`双亲委派`机制来取代jdk-class

  - java.util.concurrent.ThreadPoolExecutor#execute

  ```java
  // 重写: java.util.concurrent.ThreadPoolExecutor
  public void execute(Runnable command) {
    if (command == null)
      throw new NullPointerException();
  
    String lastLocation = Thread.currentThread().getStackTrace().length >= 2 ? Thread.currentThread().getStackTrace()[2].toString() : " - ";
    System.out.println("ThreadPoolExecutor execute" +
                       " threadName:" + Thread.currentThread().getName() + " lastLocation:" + lastLocation);
    ...
  }
  ```

- 3.启动应用,标记有限加载器`-Xbootclasspath/p:BOOT-INF/lib/holmes-api-priorityLoader-1.0.0-SNAPSHOT.jar`

  ```yaml
  # idea开发模式: 增加VM options
  -Xbootclasspath/p:/Users/liuxiang/Desktop/work/qiye/holmes-api-qiye/priorityLoader/target/classes
  
  # 服务器运行模式:
  1.先解压: jar xf holmes-api-qiye.jar
  2.再启动: java -Xbootclasspath/p:BOOT-INF/lib/holmes-api-priorityLoader-1.0.0-SNAPSHOT.jar -jar holmes-api-qiye.jar
  ```

- 4.分析&确诊

# 方法作用

- 覆盖jdk-class来`诊断源码问题`或`改写源码实现`
- 不仅可覆盖jdk,还能覆盖一切应用所使用的外置jar包
- 为工程外源码增加切面(代理),实现一些特殊能力(如:自识别线程池监控)

# 风险

- 覆盖的目标jar文件一旦被更新,覆盖类也需要同步.否则覆盖类的基础状态过久可能导致问题.

- 办法: 使用javaagent来动态实现,在原字节码的基础上增加`切面代理`和`改写实现`


