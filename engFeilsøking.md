> For Norwegian, see [[Feilsøking]]

# Troubleshooting and limitations of the REST API
This page describes what you can expect from the REST API when it comes to API keys, limitations, caching and error responses, and how to find out why a call does not give what you expected. See [[API keys|engAPI-nøkler]] for how to get a key, [[REST (json)|engREST-(json)]] for URL syntax and [[Recipes for the REST API|engOppskrifter]] for ready-made examples.

**Contents**
1. [Is my key being used?](#1-is-my-key-being-used)
2. [Limit on anonymous calls](#2-limit-on-anonymous-calls)
3. [Caching and how often the data changes](#3-caching-and-how-often-the-data-changes)
4. [Error response: 404](#4-error-response-404)
5. [Large responses and pagination](#5-large-responses-and-pagination)
6. [Need to fetch a lot? Use the dump](#6-need-to-fetch-a-lot-use-the-dump)
7. [Did you not get an answer to your question?](#7-did-you-not-get-an-answer-to-your-question)

---

## 1. Is my key being used?
**An invalid or missing key does not give an error message.** The call gets a response (HTTP 200) as usual, but is treated as an anonymous call and counted against the anonymous quota (see section 2). If you have misspelled the key or sent it in the wrong header, you will therefore see no error until the quota is used up.

You check that the key is recognised by looking at the response headers (`-i` in curl shows them):
```
curl -i -H "x-api-key: <your key>" https://data.udir.no/kl06/v201906/fagkoder/NOR1260
```
Look for these headers:

| Header | With a valid key | Without a key, or with an invalid key |
|---|---|---|
| `x-sub-name` | the name of your subscription | `anonymous` |
| `x-sub-product` | for example `Ubegrenset tilgang` | `Anonymous` |
| `x-remaining` / `x-total-calls` | not present | present (for example `99` and `100`) |

If it says `anonymous` or `Anonymous`, your key was not used. Check that:
- the header is named exactly `x-api-key`
- the key was copied without extra spaces or line breaks
- the subscription in the [API management portal](https://grep-apikeys.udir.no/) is active and applies to the product "Ubegrenset tilgang" ("Unlimited access")

## 2. Limit on anonymous calls
Since 1 October 2026, anonymous calls (without a key) are limited to approx. 100 calls per 60 seconds. See [[API keys|engAPI-nøkler]]. Anonymous responses have the headers `x-total-calls` (the quota) and `x-remaining` (approximately how many calls you have left).

The number is indicative. `x-remaining` does not count down entirely evenly, so do not use it as an exact counter.

With a key (the product "Ubegrenset tilgang") there is no such limit. If you are building something that runs regularly or fetches many objects, always use a key.

> **We are looking into this:** We have not yet documented exactly what you get back when the limit is actually hit (status code, message and any `Retry-After` header), or whether the limit applies per IP address or in some other way. In our own tests (115 anonymous calls in under a minute) we only got successful responses. Write your code so that it tolerates a call failing: check the status code, do not assume the response is valid JSON, and wait a little before you retry. We will update this page when we know more.

## 3. Caching and how often the data changes
- Successful responses have `Cache-Control: public,max-age=3600`. You can thus reuse a response for an hour without asking again.
- The responses have no `ETag` or `Last-Modified`. A conditional call (`If-None-Match`) therefore still returns the full response again.
- Each object has the property `sist-endret` ("last changed") with the time of the last change. You can use it to see whether something has changed since you last fetched it.
- The dump ([[Dump|engDump]]) is generated every night and is usually finished around 00:30.

## 4. Error response: 404
If the address does not exist, you get HTTP 404 with a JSON response:
```json
{"message":"UTDANNINGSPROGRAMMER ble ikke funnet","info":null}
```
(The message means "UTDANNINGSPROGRAMMER was not found".) It is almost always one of two things:
- **Wrong list name.** The name of a list is not always a simple plural of the type name. Education programmes, for example, are at `/utdanningsprogram`, not `/utdanningsprogrammer`. Look up the right address in [Recipes](engOppskrifter#find-the-right-list-address) or in [[List of all types in Grep|engListe-over-alle-typene-i-Grep]].
- **A code that does not exist.** You get 404 if the code does not exist. Be especially careful with curricula: LK20 curricula are written with two digits before the hyphen (`NOR01-08`), whereas LK06 curricula have one (`NOR1-05`), and they are on separate lists (`/laereplaner-lk20` and `/laereplaner`). See [[Recipes|engOppskrifter]].

404 responses are not cached (`Cache-Control: no-cache,no-store`).

**You do not get 404 for expired objects.** If you look up an older revision of a curriculum, for example `NOR01-07` (which no longer applies), you get an ordinary response (200) without a warning. The same applies to expired subject codes and education programmes. The API keeps everything, and it is up to you to check whether the object applies now: look at `status`, and for curricula also `gyldig-fra` and `gyldig-til`. See [[Recipes|engOppskrifter]] for how.

## 5. Large responses and pagination
The lists have no pagination. The whole list comes as one JSON array. The list of all LK20 curricula, for example, is approx. 300 kB. Use `?lang=nob` (or another language) to get smaller responses, see [[Recipes|engOppskrifter]].

Also remember that the lists only contain basic information (code, title, status). Look up `url-data` to get the whole object, see [[REST (json)|engREST-(json)]].

**Some field names differ between the list and the single lookup.** In the lists of core elements, competence aims, competence aim sets and verbs (LK20), the reference to the curriculum is called `tilhoerer_laereplan` (with an underscore), while the single lookup has `tilhoerer-laereplan` (with a hyphen). In the list of programme areas, the reference to the education programme is called `tilhoerer_utdanningsprogram`, while the single lookup has `utdanningsprogram-referanse`. The names are kept as they are so as not to break the API contract for v201906. In SPARQL the property is called `u:tilhoerer-laereplan`.

## 6. Need to fetch a lot? Use the dump
If you need to fetch everything, or a very large number of objects, it is faster and kinder to the service to download the dump than to traverse the whole API with thousands of calls. See [[Dump|engDump]].

## 7. Did you not get an answer to your question?
See [[Contact us|eng_Ta-kontakt-med-oss]]. Please state which URL you called, the time, and the response you got (preferably with the headers from `curl -i`), but **never the key itself**.
