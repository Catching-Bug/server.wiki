# Overview
대용량 데이터를 고민하는 해결책으로 파티셔닝을 생각했습니다.

이번 글을 파티셔닝을 적용하는 과정을 기록하겠습니다.

# 파티셔닝이란?

파티셔닝을 적용하기 전에 파티셔닝에 대해서 알아야합니다.

파티셔닝을 정리한 글이 존재하여, 링크를 공유하겠습니다.

[✅ 파티셔닝이란?](https://github.com/Cha-Young-Ho/TIL/tree/main/DB/Partition)

# 대상 테이블 살펴보기
<img width="372" alt="image" src="https://user-images.githubusercontent.com/79268661/186257875-b54fe407-05a2-4c4c-98b4-1ef4667bf56f.png">

대상 필드는 위와 같이 이루어져있습니다.

파티셔닝 대상 후보군은 다음과 같습니다.

* region
* city
* town
* created_time

# 파티셔닝 대상 컬럼 정하기
먼저 해당 서비스에서는 region, city, town 단위로 게시물을 조회하는 기능이 존재합니다.

그리하여 region, city, town을 가장먼저 후보군으로 생각했습니다.

## region
해당 컬럼으로 다루게될 데이터의 건수가 너무나 많습니다. 그리하여 region으로 결정하였습니다.

## city
해당 컬럼도 region과 마찬가지로 다루게될 데이터의 건수가 많습니다. 그리하여 추 후에 subpartition으로 파티셔닝하기로 결정하였습니다.
당장은 적용하지 않았습니다.

## town
비교적으로 데이터의 수가 작습니다. 또한 파티셔닝하게될 경우 town에 해당하는 기준 데이터 수가 너무나 많이 존재하여 배제하였습니다.

## created_time
해당 서비스는 날짜별로 데이터를 조회하는 기능이 필요없습니다. 그래서 후보군에서 제외시켰습니다.

# 파티셔닝 종류 정하기

파티셔닝 종류는 여러가지 존재합니다. 분할 기법 각자 특징과 장단점이 존재합니다.

해당 서비스는 조회 시, 레코드의 모든 값을 사용하기 때문에 수평 분할 전략을 채택하였습니다.

# 파티셔닝 분할 기준 정하기

## 범위 분할
채택하지 않았습니다. 이유는
제가 파티셔닝할 "region"은 문자열입니다. 그래서 범위가 존재하지 않습니다.

## 해시 분할
채택하지 않았습니다. 이유는
특정한 해시함수를 통과시켜 테이블을 파티션하는 방법이라고 이해하고 있습니다.
특정 해시함수를 통과시켜서 테이블을 구분하게되면, "region"단위로 조회할 경우 더욱 안좋은 성능 저하가 생길거라고 생각이 들었습니다.

## 목록 분할
채택하였습니다. 이유는
파티셔닝할 "region"은 문자열이고, 우리나라 행정구역이 손으로 직접 적을 수 있을 정도의 개수이기 때문입니다.

## 합성 분할
염두에 두고 있습니다. 이유는
추 후 "city" 단위로 적용하게 될 subpartition 때문입니다.

# DDL

파티셔닝을 위해서 테이블을 ddl을 통하여 직접 생성하였습니다.

> 기타 다른 테이블은 생략하겠습니다.

다음은 파티셔닝할 테이블인 _**board**_ 의 DDL을 살펴보겠습니다.

```sql
CREATE TABLE board(
   id bigint not null auto_increment,
        created_time datetime(6),
        city varchar(255),
        board_content varchar(255),
        detail_location varchar(255),
        latitude double precision not null,
        longitude double precision not null,
        region varchar(255),
        board_title varchar(255),
        town varchar(255),
        host_id bigint,
		key id (id)
)
partition by list columns (region)(
partition region_1 VALUES IN ('경상남도'),
partition region_2 VALUES IN ('서울특별시')
);
```
모든 구역을 파티션하기 전에 임시로 더미데이터로 넣었던 내용을 토대로 2가지("경상남도", "서울특별시")만 파티셔닝을 진행했습니다.
region 단위인 "도, 시"는 직접 입력할 수 있기에 list로 하였습니다.

## DDL을 직접 작성한 이유

파티셔닝을 진행하면서 수많은 에러를 경험했습니다.

### ERROR 1178

해당 에러 메세지는 다음과 같습니다.

> The storage engine for the table doesn't support native partitioning

해당 에러에 대해서 조사하는 중에 mysql의 엔진인 "InnoDB"는 파티션을 지원안한다는 것을 알았습니다.

처음에는 DDL을 직접 작성하지 않고 JPA가 Auto로 생성해주는 테이블을 사용하였습니다.

JPA의 auto ddl을 살펴보았습니다.

```sql
 create table board (
       id bigint not null auto_increment,
        created_time datetime(6),
        city varchar(255),
        board_content varchar(255),
        detail_location varchar(255),
        latitude double precision not null,
        longitude double precision not null,
        region varchar(255),
        board_title varchar(255),
        town varchar(255),
        host_id bigint,
        primary key (id)
    ) engine=InnoDB
```

engine을 "InnoDB"로 설정해준다는 것을 파악했고, 직접 "MYISAM" 엔진으로 설정해주어야겠다는 생각으로 DDL을 직접 작성했습니다.


### InnoDB vs MYISAM
두 엔진의 차이가 궁금해서 찾아보았습니다.

> InnoDB와 MYISAM 엔진의 차이는 세컨더리 인덱스(pk외에 다른 컬럼이 인덱스로 저장되어 있는 인덱스)에 어떠한 값이 저장되어 있냐의 차이라고 합니다. MYISAM 엔진은 실제 데이터의 물리적인 주소가 저장되어 있고, InnoDB는 대상 데이터의 pk인 논리적인 주소가 저장되어 있다고 합니다.

위에 대한 제 생각으로는 파티셔닝은 실제 물리 테이블을 나누는 작업이기 때문에 InnoDB 엔진으로 수행하게 되면 
실제 데이터는 논리 주소로 저장되어 있기 때문에 지원안해준다고 생각이 듭니다!

### ERROR 1503
해당 에러 메세지는 다음과 같습니다.
> A PRIMARY KEY must include all columns in the table's partitioning function

이 에러 메세지는 pk에 대한 에러였습니다.

원인 파악을 아직 하지 못하였습니다.

다시 한번 auto ddl 을 살펴보았습니다.

primary key를 지정해주는 항목에서 다음과 같이 생성된 것을 볼 수 있습니다.

```sql
primary key (id)
```

해당 항목을 다음과 같이 수정하여 해결하였습니다.

```sql
key id (id)
```

위의 두 가지 이유 때문에 DDL을 직접 작성하게되었습니다.

# 결론
파티셔닝을 진행하면서 온갖 에러를 경험하였습니다.

하지만 최종적으로 해결하지 못한 에러가 생겼습니다.

## ERROR 1506
해당 에러 메세지는 다음과 같습니다.

> Foreign keys are not yet supported in conjunction with partitioning

현재 mysql에서는 외래키가 존재하는 테이블의 파티셔닝을 지원하지 않는다는 의미였습니다.

> 결과적으로 무료버전을 사용하고있는 본인은 board 테이블을 무조건 외래키를 지정해주어야 하는 상황이었고, board 테이블에 대한 대용량 처리를 고민하고 있었습니다. 백수인 저로써는 유료버전을 사용할 수 없기에 해당 고민을 멈추고 파티셔닝을 통한 성능 완화를 기대하지 못하였습니다.






