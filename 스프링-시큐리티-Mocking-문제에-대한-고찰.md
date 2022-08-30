# Overview

Controller를 테스트하면서 테스트에 문제가 생겼습니다.

> 현재 스프링 시큐리티를 통해서 SecurityContext를 이용하여 인증을 수행하고 있습니다.

## 구현된 코드

스프링 시큐리티는 _**GenericFilterBean**_을 커스텀하였습니다.

```java
SecurityContextHolder.getContext().setAuthentication(authentication);

        chain.doFilter(request, response);
``` 