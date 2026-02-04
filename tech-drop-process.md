# 이탈 처리

## 개요

테스트 진행 중 사용자가 예기치 않게 이탈하는 경우, 참가자 상태가 무한정 '진행중' 상태로 남아있는 문제를 방지하기 위한 자동 드랍 처리 시스템입니다.

## 기술 스택

- **BullMQ**: 지연된 작업(delayed job) 처리를 위한 큐 시스템
- **Redis**: BullMQ의 백엔드 스토리지 및 작업 상태 관리

## 동작 방식

### 드랍 작업 등록

참가자 생성(테스트 참가) 시 BullMQ를 통해 6시간 후 실행될 드랍 체크 작업을 큐에 등록합니다.

```typescript
// 테스트 세션 시작 시
await this.participantQueue.add(
  "check-timeout",
  { participantId: participant.id },
  {
    delay: PARTICIPANT_TIMEOUT,
    jobId: `complete-participant-${participant.id}`,
  },
);
```

### 6시간 자동 드랍 처리

6시간이 경과 후 드랍 처리 프로그램이 수행됩니다.

- 참가자 상태를 확인
- 여전히 `진행 중` 상태라면 `드랍` 상태로 변경
- 관련 미션도 순회하면서 `진행 중`과 `대기` 상태의 미션 결과들을 `드랍`으로 변경합니다.


```typescript
// Worker 처리
async process(job: Job) {
    const { participantId } = job.data;
    const participant = await this.participantsRepository.findById(participantId);
    if (!participant) {
      throw new UnrecoverableError('Participant not found');
    }

    if (participant.status === ParticipantStatus.COMPLETED) {
      return;
    }

    this.dataSource.transaction(async (manager) => {
      // 참가자 상태를 DROP으로 변경
      participant.markAsDropped();
      await this.participantsRepository.save(participant, manager);

      // 연관된 MissionResult들도 모두 DROP으로 변경
      await this.missionResultsService.dropMissionResultsByParticipantId(participant.id, manager);
    });
  }
```

## 이전에 고려했던 옵션

참가자 조회 시마다 "지금 시간 - 시작 시간"을 계산해서 일정 시간 이상 경과했으면 이탈로 표시하는 방식입니다.

```typescript
// 참가자 조회 시
const elapsedTime = Date.now() - participant.startedAt;
if (elapsedTime > PARTICIPANT_TIMEOUT) {
  participant.status = 'DROPPED';
}
```

**장점:**
- 구현이 단순하고 기존 코드에 몇 줄만 추가하면 됨
- 별도의 인프라나 도구가 필요 없음

**단점:**
- 매번 조회할 때마다 계산이 필요.
- 참가자 정보 조회 성능이 하락.
- 실제로는 진행중 상태가 남아있어서 관련 데이터가 어려움.

## 지연 큐를 도입하면서 얻은 장점

- 6시간 후에 한 번만 처리되므로, 참가자와 미션 결과가 일관되게 변경됨
- 참가자 조회할 때 추가 계산이 없이 그냥 DB의 상태값을 그대로 전달하면 됨
- 상태 변경뿐 아니라 관련된 모든 미션 결과도 함께 정리되므로 후속 처리 작업이 불필요함

## 고려사항

- **6시간 설정 근거**: 일반적인 사용성 테스트 시간을 고려한 충분한 여유 시간
- **메세지 큐**: 기존에 Token 관리 및 캐싱에 사용 중이던 Redis를 사용할 수 있는 BullMQ 사용
