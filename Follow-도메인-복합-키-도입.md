# Follow 엔티티 설계(대리키 -> 복합키)

---

## 1. 기존 설계

<img width="418" height="113" alt="image" src="https://github.com/user-attachments/assets/3e95ef7f-8b88-4306-b55f-3d9587bfbc8b" />

위의 사진은 초기 follows 테이블 설계이다.

대리 키를 이용하여 PK를 설정 해 주었고, {follwer_id, following_id}를 이용하여 DB Unique 제약조건을 걸어주었다.

즉, 사용자가 이미 걸어둔 팔로우를 못 걸도록 하였다.

---

## 2. 키에 대해

### 2-1. 슈퍼 키

튜플을 유일하게 식별할 수 있는 값이며, 1,2,3 등 여러 개로 이뤄질 수 있다.

즉, 복합 슈퍼 키 또한 가능하다는 것이다.

위의 테이블을 보면, `{팔로워 id, 팔로잉 id}`의 쌍은 튜플을 유일하게 식별할 수 있다.

때문에, `{팔로워 id, 팔로잉 id}`의 쌍을 슈퍼키로 선정한다.

### 2-2. 후보 키

슈퍼키에서 후보키를 선정할 수 있다.

유일성(모든 튜플을 유일하게 구별) + 극소성(구성 속성 중 어떤 것도 빼면, 유일성이 깨짐) + NULL 불가를 만족해야 한다.

`{팔로워 id, 팔로잉 id}`는 그 또한 충족한다.

### 2-3. 기본 키

여러 후보키 중 하나를 선정하여, 대표로 삼는다.

후보 키가 하나 뿐이라면, 그 후보키를 기본키로 사용하면 된다.

유일성, NULL 불가, 키 값의 변동 불가, 최대한 적은 수, 향후 키 사용 시 문제 발생 소지 X 를 만족하여야 한다.

즉, `{팔로워 id, 팔로잉 id}`는 기본 키로 삼기에 충분한 집합이다.

---

## 3. 복합 키와 조회 성능

### 3-1. follow 도메인 인터페이스

```java
//follwer와 following 유저를 찾고, Follow 생성 후 저장
FollowingCreateRes createFollow(Long followingId, Long followerId);

//followingUserId, follwerUserId를 조건으로 찾고, delete
FollowerDeleteRes deleteFollower(Long followingId, Long userId);

//userId를 통해 follower와 following을 찾아옴(userId는 followerUserId임)
FollowersReadRes readFollowers(Long userId);

//userId를 통해 follwer와 following을 찾아옴(userId는 followingUserId임)
FollowingsReadRes readFollowings(Long userId);
```

위의 인터페이스를 살펴보면, 조회 조건은 기본적으로 followerUserId, followingUserId로 진행하고 있음을 알 수 있다.

PK를 `{followerUserId, followingUserId}`인 복합 키로 둔다면 어떤 이점이 있을까?

### 3-2. PK와 클러스터링 인덱스

MySQL에서 레코드가 추가되면, 해당 레코드의 PK는 클러스터링 인덱스로 자동 생성된다.

B+Tree 구조로 PK들을 키로 데이터를 찾아간다.

데이터 베이스의 데이터 탐색은 크게 3가지가 있다.

1. 클러스터링 조회 : PK를 통해 클러스터링 인덱스를 조회

2. 세컨더리 인덱스 조회 : 세컨더리 인덱스를 조회하고, 리프 노드에 있는 PK를 추출. 다시 클러스터링 인덱스 조회

3. 풀 테이블 조회 : 세컨더리 인덱스나, PK로 조회하지 않는다면, 풀 테이블 조회를 시작한다.(해시)

1->2->3 순으로 빠르다.

즉, followingUserId와 followerUserId를 복합 PK로 둔다면, 클러스터링 조회가 가능해진다. 클러스터링 조회가 가능하다면, 성능상 이점이 있다.

다만, 앞 쪽의 컬럼만 탈 수 있기에, 순서 고려도 잘 해줘야한다.

### 3-3. 기본 키의 유일성

이전까지는 UNIQUE 제약 조건을 통해, 중복 레코드를 검사해줬다.

UNIQUE 제약 조건 시 UNIQUE 인덱스를 탐색하여, 중복을 검사한다.

때문에, 성능 상 UNIQUE 인덱스를 최소화 해 주는 것이 좋겠다.

기본 키는 애초에 유일하다.

UNIQUE 제약 조건을 없애, 불필요한 UNIQUE 제약 조건 검증을 줄이고, PK로 검증하기 때문에, 성능 이점을 가져올 수 있겠다.

---

## 4. JPA 엔티티에 복합키를 추가하는 방법

### 4-1. @EmbeddedId, @Embeddable

복합 키 컬럼을 객체로써 관리할 수 있게 한다.

```java
@Entity
@Table(name = "follows")
@Getter
@NoArgsConstructor
public class Follow implements CompositeKeyEntity<FollowId>{
    @EmbeddedId
    private FollowId followId;

    @Transient
    private boolean isNew;

    @Builder
    private Follow(FollowId followId) {
        this.followId = followId;
        this.isNew = true;
    }

    public static Follow from(User followingUser, User followerUser) {
        return Follow.builder()
                .followId(FollowId.of(followingUser, followerUser))
                .build();
    }

    @Override
    public void markNotNew() {
        isNew = false;
    }

    @Override
    public FollowId getId() {
        return followId;
    }
}
```

해당 코드는 Follow 엔티티를 나타낸다.

1. CompositeKeyEntity<FollowId>

복합 키 인터페이스를 커스텀 하여 만들어줬다.

```java
public interface CompositeKeyEntity<T> extends Persistable<T> {

    @PostPersist
    @PostLoad
    void markNotNew();
}

public interface Persistable<ID> {

	@Nullable
	ID getId();

	boolean isNew();
}
```

기본적으로 jpa에서는 "영속화 되었는가?"로 flush 시 persist()와 merge()를 호출하는 것이 나뉜다.

persist()란 비영속 상태의 인스턴스를 영속 상태로 만든다. 즉, 플러시 시점에, INSERT 쿼리를 날린다는 것이다.
 
merge()란 준영속 상태의 인스턴스를 영속 상태로 만든다.

JPA에서는 이를 ID의 유무