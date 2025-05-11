<html>
<body>
<!--StartFragment--><h1 data-start="84" data-end="112" class="">9주차 - MQTT: 초음파 센서 실습 및 개요</h1>
<h2 data-start="114" data-end="127" class="">📌 MQTT 개요</h2>
<h3 data-start="129" data-end="142" class="">🔷 MQTT란?</h3>
<ul data-start="143" data-end="320">
<li data-start="143" data-end="188" class="">
<p data-start="145" data-end="188" class=""><strong data-start="145" data-end="184">Message Queuing Telemetry Transport</strong>의 약자</p>
</li>
<li data-start="189" data-end="239" class="">
<p data-start="191" data-end="239" class=""><strong data-start="191" data-end="206">경량 메시지 프로토콜</strong>로, <strong data-start="209" data-end="239">IoT 환경에서 센서와 장치 간의 통신에 최적화</strong></p>
</li>
<li data-start="240" data-end="320" class="">
<p data-start="242" data-end="320" class="">TCP/IP 기반으로 작동하며, <strong data-start="260" data-end="313">퍼블리셔(Publisher), 브로커(Broker), 서브스크라이버(Subscriber)</strong> 구조를 가짐</p>
</li>
</ul>
<h3 data-start="322" data-end="337" class="">🔷 MQTT의 특징</h3>
<ul data-start="338" data-end="534">
<li data-start="338" data-end="366" class="">
<p data-start="340" data-end="366" class=""><strong data-start="340" data-end="347">경량성</strong>: 작은 코드 및 낮은 대역폭 요구</p>
</li>
<li data-start="367" data-end="418" class="">
<p data-start="369" data-end="418" class=""><strong data-start="369" data-end="384">발행/구독 기반 통신</strong>: 클라이언트 간 직접 통신 없이 브로커를 통해 메시지를 전달</p>
</li>
<li data-start="419" data-end="534" class="">
<p data-start="421" data-end="472" class=""><strong data-start="421" data-end="448">QoS(Quality of Service)</strong> 지원: 메시지 전송 품질 수준을 선택 가능</p>
<ul data-start="475" data-end="534">
<li data-start="475" data-end="491" class="">
<p data-start="477" data-end="491" class="">QoS 0: 한 번만 전송</p>
</li>
<li data-start="494" data-end="512" class="">
<p data-start="496" data-end="512" class="">QoS 1: 최소 한 번 전송</p>
</li>
<li data-start="515" data-end="534" class="">
<p data-start="517" data-end="534" class="">QoS 2: 정확히 한 번 전송</p>
</li>
</ul>
</li>
</ul>
</body>
</html>

# MQTT 통신 구조

![image](https://github.com/user-attachments/assets/15b27d87-24b0-4980-95d9-692ada4925eb)


<html>
<body>
<!--StartFragment--><div class="markdown-heading" style="box-sizing: border-box; position: relative; color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 class="heading-element" style="box-sizing: border-box; margin-top: 24px; margin-bottom: 16px; font-size: 1.5em; font-weight: 600; line-height: 1.25; padding-bottom: 0.3em; border-bottom: 1px solid rgba(209, 217, 224, 0.7);">HTTP vs MQTT 비교</h2><a id="user-content-http-vs-mqtt-비교" class="anchor" aria-label="Permalink: HTTP vs MQTT 비교" href="https://github.com/iamingyun/SmartDevice_2025-1/wiki/9%EC%A3%BC%EC%B0%A8_MQTT-%EC%B4%88%EC%9D%8C%ED%8C%8C%EC%84%BC%EC%84%9C-%EC%8B%A4%EC%8A%B5#http-vs-mqtt-%EB%B9%84%EA%B5%90" style="box-sizing: border-box; background-color: transparent; color: rgb(9, 105, 218); text-decoration: underline; float: left; padding-right: 4px; margin: auto; line-height: 1; position: absolute; top: 19.0938px; left: -28px; display: flex; width: 28px; height: 28px; border-radius: 6px; opacity: 0; justify-content: center; align-items: center; transform: translateY(calc(-50% - 0.3rem)); text-underline-offset: 0.2rem;"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
항목 | HTTP | MQTT
-- | -- | --
사용 사례 | 웹 애플리케이션, API | IoT, 실시간 메시징
프로토콜 | 요청-응답 | 게시-구독
통신 방식 | 동기 통신 | 비동기 통신
연결 유지 | 요청 후 연결 종료 | 연결 유지 가능
대역폭/리소스 | 높음 | 낮음
메시지 크기 | 큰 메시지 전송 가능 | 작은 메시지에 최적화
확장성 | 서버 확장성 제한 | 수백만 클라이언트 지원 가능
신뢰성 | 데이터 손실 가능 | 다양한 QoS 지원, 데이터 신뢰성 보장
보안 | 별도 보안 추가 필요 | SSL/TLS 지원

<!--EndFragment-->
</body>
</html>