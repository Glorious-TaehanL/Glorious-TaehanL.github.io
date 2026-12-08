---
title: "분산처리 공부 0일차: 2주 로드맵"
short_title: "0일차 · 로드맵"
date: 2026-12-08 18:10:00 +0900
topic: 분산처리
order: 0
toc: false
read_time: false
keywords:
  - { name: 일정, anchor: schedule }
  - { name: 진행 방식, anchor: method }
  - { name: 2주 뒤에, anchor: after }
# 일정표. 같은 topic 에 order 가 day 와 같은 노트가 있으면 자동으로 링크되고 완료로 표시된다.
plan:
  - { day: 1,  title: "부분 실패",                   question: "응답이 안 오면 성공일까 실패일까" }
  - { day: 2,  title: "멱등성과 전달 보장",           question: "정확히 한 번은 어떻게 만드나" }
  - { day: 3,  title: "분산 트랜잭션: 2PC, 사가",     question: "여러 DB를 모두 되거나 모두 안 되게 하려면" }
  - { day: 4,  title: "시간과 순서",                 question: "서버 시계를 믿을 수 없을 때 \"먼저\"를 어떻게 정하나" }
  - { day: 5,  title: "복제 ①: 리더 기반",           question: "방금 쓴 글이 왜 안 보이나 (복제 지연)" }
  - { day: 6,  title: "복제 ②: 멀티 리더, 리더리스", question: "정족수(W+R>N)와 동시 쓰기 충돌 해결" }
  - { day: 7,  title: "일관성 모델",                 question: "선형성, 인과 일관성, 최종 일관성, CAP과 PACELC" }
  - { day: 8,  title: "합의 ①: 리더 선출",           question: "FLP 불가능성, 분할 뇌, 펜싱 토큰" }
  - { day: 9,  title: "합의 ②: Raft",                question: "로그 복제와 커밋 규칙" }
  - { day: 10, title: "파티셔닝",                    question: "해시·범위 분할, 일관된 해싱, 리밸런싱, 핫 키" }
  - { day: 11, title: "트랜잭션 격리",               question: "격리 수준, MVCC, 쓰기 왜곡" }
  - { day: 12, title: "배치 처리",                   question: "MapReduce와 Spark 셔플" }
  - { day: 13, title: "스트림 처리",                 question: "윈도, 워터마크, 상태 저장, 다시 보는 exactly-once" }
  - { day: 14, title: "종합",                        question: "주문·결제·포인트 시스템 하나에 전부 적용해 보기" }
---

분산처리를 2주 동안 하루에 한 주제씩 공부합니다. 이 글은 전체 일정과 진행 방식을 정리한 계획표입니다. 일차를 마치면 아래 표에 링크와 완료 날짜가 자동으로 붙습니다.

## 목표

2주 안에 분산 시스템의 **핵심 개념 지도를 한 바퀴** 그립니다. 장애, 시간, 복제, 일관성, 합의, 파티셔닝, 처리 모델을 한 번씩 다루고, 각 주제에서 "왜 어려운가"와 "실무에서 무엇을 포기하고 무엇을 얻는가"를 설명할 수 있는 수준을 목표로 합니다. 범위는 *Designing Data-Intensive Applications* 2부(분산 데이터)와 비슷합니다.

2주로 끝나지 않는 것도 분명히 해 둡니다. 합의 알고리즘을 직접 구현하거나 일부러 장애를 내 보며 검증하는 일은 읽기만으로는 남지 않으므로, 2주 뒤의 다음 단계로 둡니다.

## 일정 {#schedule}

앞 주제가 뒤 주제의 전제가 되도록 순서를 잡았습니다.

{% assign done_notes = site.study | where: "topic", page.topic %}
<table class="roadmap">
  <thead>
    <tr><th>일차</th><th>주제</th><th>핵심 질문</th><th>상태</th></tr>
  </thead>
  <tbody>
  {% for p in page.plan %}
    {% assign note = done_notes | where: "order", p.day | first %}
    <tr{% if note %} class="is-done"{% endif %}>
      <td>{{ p.day }}</td>
      <td>{% if note %}<a href="{{ note.url | relative_url }}">{{ p.title }}</a>{% else %}{{ p.title }}{% endif %}</td>
      <td>{{ p.question }}</td>
      <td>{% if note %}✅ {{ note.date | date: "%m.%d" }}{% else %}예정{% endif %}</td>
    </tr>
  {% endfor %}
  </tbody>
</table>

- 합의(8~9일차)는 내용이 많아 이틀로 나눴습니다.
- 12~13일차는 Spark·Flink 같은 대용량 데이터 처리 쪽입니다. 분산 시스템 원리에 집중하고 싶어지면 이 이틀을 복제나 합의에 더 씁니다.
- 하루에 다 못 하면 다음 날로 넘기고, 일정은 이 글에서 고칩니다.

## 진행 방식 {#method}

하루 한 주제를 같은 순서로 진행합니다.

1. **어제 질문에서 시작한다.** 전날 글 끝의 "다음에 생각해 볼 질문"에 먼저 답해 본다.
2. **상황을 먼저 푼다.** 주문, 결제, 포인트 같은 구체적인 상황 하나를 놓고, 무엇이 잘못될 수 있는지 질문에 답하며 따라간다. 답이 틀린 부분도 그대로 기록한다.
3. **이론으로 받친다.** 상황에서 쓴 설계가 어떤 이론과 이어지는지 정리한다. 논문과 연도를 함께 적는다.
4. **정리한다.** 한 장 요약, 펼쳐 보는 복습 질문, 다음 날로 이어지는 질문을 붙여 글로 올린다.

## 2주 뒤에 {#after}

**더 깊이 볼 주제**
- Paxos 상세, 비잔틴 합의
- CRDT(충돌 없이 합쳐지는 데이터 구조)
- 노드 탐지와 가십 프로토콜(SWIM)
- Google Spanner의 TrueTime

**손으로 익히기**
- MIT 6.5840(옛 6.824) 분산 시스템 강의의 실습. 특히 Raft 구현 실습은 9일차를 마친 뒤 시작하면 잘 맞습니다.

**참고 자료**
- Martin Kleppmann, *Designing Data-Intensive Applications*
- Diego Ongaro, John Ousterhout, "In Search of an Understandable Consensus Algorithm" (2014), Raft 논문
