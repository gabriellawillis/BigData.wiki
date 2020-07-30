* Part 1: Hadoop Map Reduce Spark - Finding Facebook Common Friends
  * Gabriella Willis: https://github.com/gabriellawillis/BigData/wiki/Exam-2-Part-1:-Facebook-Friends
* Part 2: Spark Data Frame
  * Elizabeth Nastoff: https://github.com/elizabeth-nastoff/Exam_2
  * Jun Yang: https://github.com/jun0405/CS490/wiki/Lab-2
* Part 3: Spark Streaming Task
  * Uyen Dang: https://github.com/uyendang/CS5590---Big-Data-Programming/wiki/Project-2
* Part 4: Spark GraphX Task
  * Brett Recker: https://github.com/brettrecker/CS5590-BDP/wiki/Project-based-Exam-%232


# Part 1 Source Code: 

[SourceCode](https://github.com/gabriellawillis/BigData/blob/master/Project2/src/main/scala/Project2FacebookFriends.scala)

# Technology Used:

* Github
* IntelliJ

# a) Implement MapReduce algorithm for finding Facebook common friends' problem and run the MapReduce job on Apache Spark. 

## Create Mapper Function

    def FacebookMapper(line: String) = {
      val words = line.split(" ")
      val key = words(0)
      val pairs = words.slice(1, words.size).map(friend => {
        if (key < friend) (key, friend) else (friend, key)
      })
      pairs.map(pair => (pair, words.slice(1, words.size).toSet))
    }

## Create Reducer Function

    def FacebookReducer(accumulator: Set[String], set: Set[String]) = {
        accumulator intersect set // Accumulator is used to intersect the data to find mutual friends
      }

      // given input file = facebook_combined.txt
      val file = sc.textFile("/Users/gabriellawillis/Desktop/facebook_combined.txt")

      val results = file.flatMap(FacebookMapper)
        .reduceByKey(FacebookReducer)
        .filter(!_._2.isEmpty)
        .sortByKey()

     results.collect.foreach(line => {
         println(s"${line._1} , (${line._2.mkString(" ")})")})

## Output Facebook Friends Data

![](https://github.com/gabriellawillis/BigData/blob/master/Project2/Screenshot/SuccessScreenshot.png)