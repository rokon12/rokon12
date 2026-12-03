---
layout: "post"
title: "Two First-Place Wins in the Oracle ACE MySQL Content Bounties"
date: "2026-12-03"
categories: ["Career & Community"]
tags: ["java", "mysql", "oracle ace", "json duality views", "mysql rest service", "ai"]
description: "Two Foojay articles about a Java order-management app won first place in Oracle ACE bounties for MySQL JSON Duality Views and MySQL REST Service."
excerpt: "Two Foojay articles about a Java order-management app won first place in Oracle ACE bounties for MySQL JSON Duality Views and MySQL REST Service."
featured_image: "/images/oracle-ace-mysql-json-duality-views-winners.jpg"
image: "/images/oracle-ace-mysql-json-duality-views-winners.jpg"
---

I got some good news from the Oracle ACE team today. Two articles I wrote for Foojay took first place in the MySQL Content Bounties. Both grew out of the same small Java app for an online shop.

If you build Java apps with MySQL, the first article shows how to replace the Java code that stitches query results into an order. The second shows how to let an AI assistant request a cancellation and give the customer the final say. Both articles link to runnable examples and test results.

## Reading an order with MySQL JSON Duality Views

<figure>
  <img src="/images/oracle-ace-mysql-json-duality-views-winners.jpg" alt="MySQL JSON Duality Views bounty winners. Bazlur Rahman placed first, Sanjeeva Kumar second, and Morad Alshammari third." width="1200" height="675" fetchpriority="high" decoding="async">
  <figcaption>MySQL JSON Duality Views Content Bounty winners. Image from Oracle ACE.</figcaption>
</figure>

MySQL assembled an order, its customer, and its line items into one JSON document from four relational tables. That made reads simpler for both the Java API and a local AI assistant with read-only tools. The writes surprised me. When I left out a line item, MySQL deleted it. When I left out the etag, a stale write overwrote a newer cancellation.

[Read One Database, Two Models on Foojay](https://foojay.io/today/one-database-two-models-mysql-json-duality-views-java/).

## Requesting a cancellation with MySQL REST Service

<figure>
  <img src="/images/oracle-ace-mysql-rest-service-winners.jpg" alt="MySQL REST Service bounty winners. Bazlur Rahman placed first, Tamilselvan Perumal second, and Nada Bashar third." width="1200" height="675" loading="lazy" decoding="async">
  <figcaption>MySQL REST Service Content Bounty winners. Image from Oracle ACE.</figcaption>
</figure>

For the follow-up, I gave the assistant a way to request a cancellation. It could create a pending request for the signed-in customer through MySQL REST Service. A person had to review and confirm it, and MySQL checked the order again before cancelling it. If the order had shipped in the meantime, the cancellation was rejected.

[Read Letting a Java AI Agent Request Cancellations with MySQL REST Service on Foojay](https://foojay.io/today/java-ai-agent-mysql-rest-service-cancellations/).

You can find all nine winning entries in the [Oracle ACE announcement](https://blogs.oracle.com/ace/celebrating-the-winners-of-three-mysql-content-bounties-building-secure-and-ai-friendly-applications).
