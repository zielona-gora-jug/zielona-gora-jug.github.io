---
layout: post
title: "Spotkanie #83 - Kolektor OpenTelemetry oraz Event-driven w praktyce"
date: 2026-12-28 16:22:03 +0100
comments: true
categories: 
---

Startujemy z nowym sezonem JUG! Kontynuujemy zeszłoroczny zwyczaj spotykania się w Piekarni Cichej Kobiety (ul. Fabryczna 13) o godzinie 19:00 we czwartki. Tym razem będzie to <b>29 października</b>.

Na "dzień dobry" zaprezentuje się nam dwóch prelegentów, z których jeden będzie debiutantem:

<ul>
	<li><b>Marcin Stożek</b> - <i>From Edge to Gateway: architektura wdrożenia kolektora OpenTelemetry</i>.
	<li><b>Marek Wilniewiec</b> (po raz pierwszy na scenie) - <i>Event-Driven w praktyce: Od prostego brokera po produkcyjne pułapki</i>.
</ul>

Abstrakty poniżej. Zapisy na <a href ="https://www.meetup.com/zielona-gora-jug/events/316964392/" target="_blank">Meetup</a>.

Naszym sponsorem jest <a href="" target="_blank">Elastic</a>, firma Search AI, pomaga każdemu znaleźć potrzebne odpowiedzi w czasie rzeczywistym, wykorzystując wszystkie dane i na dużą skalę. Rozwiązania Elastic w zakresie wyszukiwania, obserwowalności, bezpieczeństwa i generatywnej sztucznej inteligencji są zbudowane na platformie Elastic Search AI, łącząc precyzję wyszukiwania ze sztuczną inteligencją.

[{% img center /images/elastic-logo.png Elastic %}](https://www.elastic.co/)

<!-- more -->

<b>Prezentacja Marcina:</b>
<i>W miarę jak adopcja OpenTelemetry rośnie, Kolektor staje się kręgosłupem Twojej obserwowalności – jednak jego efektywne wdrożenie wymaga wiedzy o tym, co i gdzie uruchomić. Omówimy pełny cykl życia floty kolektorów: od demistyfikacji binariów (wersje standardowe, EDOT oraz niestandardowe kompilacje OCB), przez odwzorowanie topologii wdrażania – od agentów brzegowych (edge agents) po scentralizowane bramy (gateways) – aż po radzenie sobie z zarządzaniem flotą na dużą skalę: od konfiguracji statycznych po dynamiczną orkiestrację za pomocą OpAMP</i>

<b>Marcin o sobie:</b> Za dnia pomagam zbierać dane do Elastica, po nocach pomagam przy tworzeniu OpenTelemetry. Wierny fan pracy zdalnej. Programowanie zaczynałem od zeszytu w kratkę, w którym w drugiej klasie podstawówki na piechotę wyliczałem bajty potrzebne do wyświetlenia obrazka na C64.
Od tego czasu brałem udział w wielu projektach z różnych dziedzin, od bezpieczeństwa w kolejkach MQ po Hadoopa, od monolitu do mikroserwisów poprzez Dockera i Kubernetes - zawsze gdzieś wokół infrastruktury.
Kolekcjonuję stanowiska, pracowałem jako tester, developer, administrator, menadżer zespołu - aktualnie jako menadżer produktu.
Szerzę zarazę automatyzacji, GNU/Linuksa oraz Vima. Niekoniecznie w tej kolejności.

<b>Agenda prezentacji Marka:</b>

<ol>
<li>Kiedy async zamiast HTTP? – zalety, zastosowania i kompromisy.
<li>Dual write i transakcje rozproszone – na czym polega problem, kiedy potrzebujemy Sagi, a kiedy nie?
<li>Outbox Pattern – jak niezawodnie publikować wiadomości?
<li>Wybór narzędzi – pg-boss, RabbitMQ czy Kafka?
<li>At-least-once delivery i idempotencja – co zrobić z duplikatami i eventual consistency?
<li>Kolejność wiadomości – partitioning keys, wielu konsumentów i pułapki orderingu.
<li>Failures & retries – ponowienia, poison messages, dead letter queues i ich wpływ na kolejność.
</ol>

<b>O Marku:</b> Hands-on Fullstack Tech Lead w BIOT sp. z o.o., z ponad 15-letnim doświadczeniem w tworzeniu oprogramowania. Na co dzień projektuje i rozwija systemy rozproszone oraz architekturę platformy Smart City, wykorzystywanej w setkach miast w Europie i na świecie. Specjalizuje się w Node.js, mikroserwisach i architekturze Event-Driven, ze szczególnym naciskiem na niezawodność i skalowalność systemów produkcyjnych.