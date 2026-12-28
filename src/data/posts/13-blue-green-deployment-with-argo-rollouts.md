---
title: '배포 체계를 바꾸며 Blue/Green을 선택한 이유'
publishDate: '2026-09-11'
description: 'Argo Rollouts의 active Service selector 전환으로 Blue/Green을 구성하고 Istio 라우팅과의 역할을 정리한 경험'
introText: '기존 버전이 요청을 처리하는 동안 새 버전을 준비하기 위해 선택한 Blue/Green 배포. Argo Rollouts와 Istio의 역할, 전환과 복구에서 고려할 점을 돌아봅니다.'
author: '말랑누오'
tags: ['Kubernetes', 'Argo Rollouts', 'Blue/Green', 'Istio', 'GitOps']
slug: 'blue-green-deployment-with-argo-rollouts'
---

# 배포 체계를 바꾸며 Blue/Green을 선택한 이유

그루핀에서 Kubernetes 환경을 운영하며 배포 체계를 개선할 때, 새 버전을 서비스에 반영하는 방식도 함께 고민했습니다.

배포 과정에서 중요하게 생각한 것은 기존 서비스가 요청을 처리하는 동안 새 버전을 준비하고, 준비가 완료된 후 트래픽을 전환할 수 있는 구조였습니다. 이를 위해 **Argo Rollouts를 활용한 Blue/Green 배포**를 구성했습니다.

외부 요청을 받는 경로에는 Istio Gateway와 VirtualService를 사용했습니다. 실제 Blue/Green 전환은 Argo Rollouts가 **active Service의 selector를 변경하는 방식**으로 처리했습니다.

## 기존 버전을 유지하면서 새 버전을 준비하고 싶었다

애플리케이션을 배포할 때는 새 버전이 실행되는 것만큼 기존 요청에 미치는 영향도 중요합니다.

새 Pod가 준비되기 전에 기존 Pod가 종료되거나, 준비되지 않은 새 버전으로 요청이 전달되면 서비스에 영향을 줄 수 있습니다. 특히 배포 직후 문제가 발견됐을 때 이전 버전으로 돌아갈 방법도 미리 고려해야 합니다.

Blue/Green은 기존 버전과 새 버전을 구분해 운영하는 배포 방식입니다.

- **Blue**: 현재 운영 트래픽을 처리하는 버전
- **Green**: 새롭게 배포하고 준비하는 버전

기존 Blue가 요청을 처리하는 동안 Green을 별도로 준비하고, 전환할 준비가 되면 운영 트래픽을 Green으로 넘깁니다. 새 버전 준비와 트래픽 전환을 구분할 수 있다는 점이 특징입니다.

```text
전환 전

사용자 요청
    ↓
Blue 버전 ── 운영 트래픽 처리

Green 버전 ─ 새 버전 준비
```

```text
전환 후

사용자 요청
    ↓
Green 버전 ─ 운영 트래픽 처리

Blue 버전 ── 이전 버전
```

그루핀에서는 이 과정을 Argo Rollouts 중심으로 관리하는 방향을 선택했습니다.

## Argo Rollouts가 active Service의 대상을 변경했다

Argo Rollouts는 Kubernetes 환경에서 배포 전략을 관리하는 도구입니다. Blue/Green 전략에서는 기존 버전과 새 버전의 ReplicaSet을 관리하고, Service가 선택하는 Pod를 변경해 트래픽 전환을 수행할 수 있습니다.

그루핀에서는 Argo Rollouts가 **active Service의 selector를 새 버전의 Pod를 가리키도록 변경**하는 방식으로 전환했습니다.

개념적으로 보면 다음과 같습니다.

```text
전환 전

active Service
      ↓
Blue 버전 Pod
```

```text
전환 후

active Service
      ↓
Green 버전 Pod
```

외부에서 요청을 보내는 입장에서는 같은 Service를 사용하지만, 해당 Service가 선택하는 Pod가 이전 버전에서 새 버전으로 바뀌는 구조입니다.

여기서 Kubernetes Service와 Argo Rollouts의 역할은 다릅니다. Service는 selector에 맞는 Pod로 트래픽을 전달하고, Argo Rollouts는 배포 진행 상황에 맞춰 active Service가 선택할 대상을 변경합니다.

## Istio Gateway와 VirtualService는 요청 경로를 담당했다

당시 외부 요청 경로에는 Istio Gateway와 VirtualService를 사용했습니다. 애플리케이션 Pod에는 Istio sidecar 구조도 적용되어 있었습니다.

각 구성 요소의 역할을 나누면 다음과 같습니다.

- **Istio Gateway**: 외부 요청을 받을 포트, 호스트, 프로토콜, TLS 등의 진입 조건을 정의합니다.
- **VirtualService**: 호스트나 경로 등의 조건에 따라 요청을 어떤 서비스로 전달할지 라우팅 규칙을 정의합니다.
- **Kubernetes Service**: selector에 맞는 Pod를 서비스의 엔드포인트로 연결합니다.
- **Argo Rollouts**: Blue/Green 배포를 진행하면서 active Service가 가리키는 버전을 변경합니다.

일반적으로 요청 흐름은 다음과 같이 이해할 수 있습니다.

```text
외부 요청
   ↓
로드밸런서
   ↓
Istio ingress gateway
   ↓
VirtualService의 라우팅 규칙
   ↓
active Service
   ↓
Blue 또는 Green 버전 Pod
```

예를 들어 VirtualService가 계속 같은 active Service를 목적지로 바라보는 구성이라면, Argo Rollouts가 active Service의 selector를 변경할 때 Service가 선택하는 Pod 버전이 바뀝니다.

다만 이 그림은 **역할을 이해하기 위한 일반적인 구성 예시**입니다. 당시 VirtualService가 active Service를 직접 가리켰는지 등 구체적인 라우팅 설정까지 이 그림으로 단정하는 것은 아닙니다.

이번 구성에서 핵심은 **외부 요청 경로에 Istio Gateway와 VirtualService를 사용했고, Blue/Green 전환은 Argo Rollouts가 active Service의 selector를 변경하는 방식이었다는 점**입니다.

## DestinationRule을 이용한 전환과는 어떻게 다를까?

Istio를 이용하면 다른 방식으로도 버전별 트래픽을 제어할 수 있습니다.

예를 들어 하나의 서비스에 서로 다른 버전의 Pod가 속해 있을 때, DestinationRule에서 Pod 라벨을 기준으로 `v1`, `v2` 같은 **subset**을 정의할 수 있습니다. 이후 VirtualService에서 어느 subset으로 요청을 전달할지 지정하는 방식입니다.

```text
VirtualService
      ↓
서비스의 v1 또는 v2 subset 선택
      ↓
해당 라벨을 가진 Pod
```

여기서 subset은 별도의 Kubernetes Service나 Pod를 만드는 기능이 아닙니다. **같은 서비스에 속한 엔드포인트를 라벨 조건으로 나눈 그룹**이라고 이해할 수 있습니다.

이 방식에서는 DestinationRule이 subset을 정의하고, VirtualService가 어느 subset으로 요청을 보낼지 결정합니다.

그루핀에서도 DestinationRule을 사용했지만, Blue/Green 트래픽 전환에는 subset을 이용한 전환 방식 대신 **Argo Rollouts가 active Service의 selector를 변경하는 방식**을 사용했습니다.

클라이온에서는 DestinationRule의 subset을 활용한 트래픽 전환 방식을 경험했습니다. 같은 버전 전환이라도 어떤 계층에서 목적지를 바꾸는지에 따라 구성이 달라질 수 있었습니다.

## 그루핀에서 Argo Rollouts를 선택한 이유

그루핀의 배포 환경은 GitOps 방식으로 전환하는 초기 단계였습니다. 당시에는 새 버전의 준비부터 운영 트래픽 전환까지를 **Argo Rollouts 중심으로 관리하는 것**에 우선순위를 두었습니다.

Argo Rollouts가 active Service의 selector를 변경하도록 구성하면, Blue/Green 배포의 진행과 서비스 전환을 같은 배포 도구를 중심으로 살펴볼 수 있습니다.

Istio DestinationRule의 subset을 이용한 버전별 라우팅은 추후 검토할 수 있는 방식으로 두었습니다. 이는 어느 한 방식이 항상 더 좋다는 뜻보다는, **당시 배포 체계의 전환 단계와 우선순위에 맞춰 선택한 결과**였습니다.

## 트래픽을 전환한 뒤에는 무엇을 확인해야 할까?

Blue/Green으로 새 버전을 준비하고 트래픽을 전환할 수 있어도, 그 자체로 모든 배포가 무중단으로 완료되는 것은 아닙니다.

일반적으로는 전환 전후에 다음 사항을 함께 살펴볼 필요가 있습니다.

- 새 버전의 Pod가 정상적으로 실행되고 준비됐는지
- 전환 이후 주요 기능이 정상적으로 동작하는지
- 오류율이나 응답 시간이 이전과 비교해 달라졌는지
- Pod의 재시작이나 애플리케이션 오류가 발생하는지
- 기존 연결이 종료되는 방식과 라우팅 변경이 반영되는 시간에 문제가 없는지
- 이전 버전으로 돌아가야 할 때 데이터베이스 스키마가 호환되는지

예를 들어 Green으로 전환한 뒤 오류율이 높아지거나 주요 기능에 문제가 생긴다면, 배포를 중단하고 이전 Blue 버전으로 되돌리는 방안을 검토할 수 있습니다.

GitOps 환경에서는 클러스터의 트래픽만 임시로 되돌리는 데 그치지 않고, 필요에 따라 **Git에 정의된 배포 설정도 정상 버전으로 되돌려** 원하는 상태가 다시 일치하도록 확인해야 합니다.

이 부분은 Blue/Green 배포를 운영할 때 고려할 수 있는 **일반적인 검증 및 롤백 흐름**입니다. 당시 실제로 사용한 검증 항목과 롤백 조건을 그대로 재현한 것은 아닙니다.

## 무중단 배포는 readiness만으로 완성되지 않는다

새 버전의 readiness probe가 성공하면 해당 Pod가 요청을 받을 준비가 됐다는 판단에 활용할 수 있습니다. 하지만 readiness가 성공했다고 해서 배포 중 사용자 영향이 없다는 뜻은 아닙니다.

기존 요청과 연결을 어떻게 처리하는지, Service의 엔드포인트 변경이 각 구성 요소에 언제 반영되는지, 애플리케이션이 종료 신호를 받았을 때 작업을 안전하게 마무리하는지도 중요합니다.

또한 Blue와 Green을 함께 유지하는 동안에는 추가 리소스가 필요합니다. 클러스터에 충분한 여유가 없다면 새 버전을 준비하는 과정 자체가 지연될 수 있습니다.

결국 무중단 배포는 특정 배포 전략 하나로 보장하기보다, **리소스 여유와 애플리케이션 종료 처리, 트래픽 전환, 검증 및 복구 방안을 함께 고려해야 하는 작업**이라고 생각합니다.

## 마치며

그루핀에서 Blue/Green 배포를 구성하며 배운 것은, 새 버전을 배포하는 것과 실제 운영 트래픽을 전환하는 과정을 구분해서 바라볼 필요가 있다는 점이었습니다.

당시에는 Argo Rollouts가 active Service의 selector를 변경하도록 구성해 전환을 관리했습니다. 외부 요청은 Istio Gateway와 VirtualService를 사용하는 경로로 전달하도록 했고, Istio의 DestinationRule을 이용한 subset 라우팅은 별도로 검토할 수 있는 선택지로 이해했습니다.

Blue/Green 배포를 도입한다고 해서 서비스 안정성이 자동으로 보장되는 것은 아닙니다. 그럼에도 기존 버전이 요청을 처리하는 동안 새 버전을 준비하고, 전환과 복구를 별도로 고민할 수 있다는 점에서 배포 과정을 더 명확하게 바라볼 수 있었습니다.
