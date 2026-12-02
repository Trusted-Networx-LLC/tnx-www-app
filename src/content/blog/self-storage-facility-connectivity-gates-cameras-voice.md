---
title: "Self Storage Facility Connectivity: Gates, Cameras, Voice"
date: "2026-12-02"
category: "Industry Spotlights"
description: "Self storage facility connectivity has to keep the gate, the cameras and the office line working as one site. How to design a network that covers all three."
author: "Carter Dewey"
readTime: "6 min read"
image: "/blog-images/self-storage-facility-connectivity-gates-cameras-voice.png"
---

Self storage facility connectivity is three networks wearing one address: the gate and keypad path that decides who gets in, the camera path that carries video off the property, and the office line a tenant calls when a code will not work. Design each one with its own failure behaviour, keep the gate and the office line on a path that survives a primary outage, and size the outbound link for video rather than for browsing.

That split matters because a storage site is not a small office with lockers behind it. Nobody is on site for most of the day, and the gate at the entrance was installed by a vendor who was not thinking about your network.

## Start with the three paths, not the carrier

Before you talk to anyone about circuits, write down what each path carries.

**Access control.** The gate operator, the keypad or call box at the entrance, the software that issues codes, and any unit-level alarms or door sensors that report through the same system. Note which of these makes decisions on site and which calls out to a server.

**Video.** The recorders, the cameras they serve, and whoever watches the footage. Separate the question of recording from the question of remote viewing, because they land on different parts of the network.

**The office.** The phone, the tenant kiosk or card terminal if there is one, the manager's PC, and the printer that runs lease paperwork. Small list, high consequence: if the office line is down, a tenant standing at the gate cannot reach a person.

That inventory also answers how many paths you need: a site whose gate controller makes its own decisions can survive a clean outage, and a site that validates every code against a hosted service cannot.

## The gate has to open when the internet does not

Ask the gate vendor one question in writing: when the wide-area link drops, does the keypad still accept a valid code? The answer decides whether an outage is an inconvenience or an evening of tenants parked at the entrance.

Where the controller holds its code list locally, an outage is survivable. Where it validates against a hosted service, there is no local fallback unless somebody builds one, and that is a conversation to have before the site goes live rather than during a storm.

Then test the answer instead of trusting it. Pull the primary path during a quiet hour, walk up to the keypad, and enter a code. Whatever happens is what tenants will experience at the worst possible moment. Record the result and the date, because the next manager will want to know whether it has ever been checked.

Give the gate its own address and a documented port map. A gate controller sharing a switch with the tenant Wi-Fi reboots when somebody's phone saturates the uplink.

## Sizing the outbound link for cameras

Camera traffic is the part of a storage site's bandwidth that people underestimate, because recording locally feels free. It is free until somebody wants a clip from last Tuesday, and then the site needs a path that can carry video outward at a useful rate.

Decide two things before you size anything: how long footage stays on site, and who needs to see it remotely. Local-only recording with occasional export needs far less outbound capacity than continuous off-site retention, and a recorder streaming everything to a cloud service consumes upstream around the clock.

Put cameras on their own segment and cap the bandwidth available to remote viewing, so a manager watching four feeds cannot starve the gate controller or the office phone. And check the site's uplink rather than its downlink: a circuit sold on download speed can be the wrong circuit for a property that sends video out.

## The office line is the part nobody inventories

The office phone is usually the oldest thing on the property and the last thing anybody documents. It is also the number tenants call, the number on the lease paperwork, and the number that forwards to a manager's mobile after hours.

If that line still arrives as copper, treat it as a migration item rather than a fixed cost. Find out where it terminates, what else shares the pair, and whether the gate intercom or an alarm panel is riding on the same service. Panels and intercoms are what make a phone migration harder than it looks, and [moving an alarm panel or intercom off a copper pair](/blog/security-system-communications-pots-to-ip-cellular) is the part to plan first.

Voice is the easy half. The office needs a number that rings somewhere a person can answer and keeps working when the primary circuit does not. Put the phone on the same secondary path as the gate, and confirm that path carries voice as well as data before you need it to.

## A site with no staff needs a failover that runs itself

A storage facility often has nobody on site to notice a dead link, which changes what failover has to do: it has to switch without a human, and it has to say that it happened.

A cellular router as the secondary path is the practical answer, sized to carry the gate, the office line and a reduced camera load rather than the whole site. Remote viewing can drop during a failover. The gate cannot. [How wireless failover behaves when the primary path dies](/blog/business-continuity-wireless-failover) is the place to start on the switching logic, and the alerting matters as much as the switching: an automatic failover nobody hears about becomes a site running on a cellular link for three months.

Test the secondary path on a schedule, with a person assigned and a place to record the result. An untested path is a rumour. The [failover readiness check](/tools/failover-readiness) walks through what a site needs in place for that test to mean something.

## Standardizing the design across a portfolio

One facility can be designed once. Twenty need a spec, because the failure mode at scale is drift: a different gate vendor at the site the company acquired last year, a different recorder, a different idea of what the office line is for.

Standardize four things and leave the rest to the site. One router platform. One addressing pattern per site. One monitoring agent reporting to the same dashboard. One cutover checklist that the installer signs. Then the per-site work is only inventory: which gate controller, how many cameras, where the recorder sits, and what the office line terminates on.

Two questions belong in that checklist for every site. Who owns the gate controller's network link when it fails — the gate vendor, the connectivity provider, or the property? And where does a monitoring alert land at two in the morning, and who answers it? A design that cannot answer both is not finished, however clean the wiring looks.

If you are standardizing connectivity across a set of storage facilities, [start with the network design](/internet-connectivity) and we will map what each property runs today, gate and office line included, before anything gets ordered.
