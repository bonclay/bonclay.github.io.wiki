# 자바 Character
* https://okky.kr/article/527371
  * 결론 : 인코딩된 한글은 인코딩에 따라 byte가 결정됨. 대표로 UTF-8은 3바이트 etc-kr은 2바이트 (String.getBytes()의 값)

# HashMap thread-safe
* https://doorisopen.github.io/developers-library/Java/2020-07-08-java-hashmap-and-thread-safe
  * 결론 : HashMap은 thread-safe하지 않음. ConcurrentHashMap은 thread-safe함. 이유는 Map을 쪼개서 락을 검.(CAS 알고리즘을 통해 원자성을 보장하여 쓰레드세이프를 보장한다.)

# Generic
* https://jehuipark.github.io/java/java-generic
  * 결론 : Runtime이 아닌 Compile 타임에 에러를 확인하기 위해 Compile시 타입이 정해짐

# Stream map, flatMap
* https://king-veloper.tistory.com/5
  * 결론 : flatMap - Collection<T>, map - Collection<Collection<T>> (Collection<Collection<T>> 형태도 Collection<T> 형태로 변환)

# Optional
* https://hbase.tistory.com/212


