## Why does elementary require Java 11 and above?

Elementary requires Java 11 due to breaking changes to `ClassLoader`s introduced in Java 9 as part of the new module system. Supporting both legacy and modularized behaviour is a hassle and maintenance burden that in our opinion, isn't worth it. We chose Java 11 over Java 9 since it's the latest widely supported LTS.

Lastly, Java 8 is ancient and reaching it's end of life soon. We encourage developers to upgrade to Java 11+ to leverage on the improvements to the language and JVM over the years since Java 8 was released.