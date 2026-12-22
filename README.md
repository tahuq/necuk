# kivos

Email address list cleaning tool: kivos normalises, deduplicates and syntax checks a list of addresses without sending any mail.

## Lists decay

Addresses collected from forms, spreadsheets and old exports arrive with stray spaces, angle brackets, display names, mixed capitals and typos in popular domains. Sending to them as they are raises bounce rates, and providers judge senders on bounces.

## Usage

```sh
kivos contacts.csv --column email -o clean.csv
kivos --suggest-typos signups.txt
kivos --merge newsletter.csv events.csv
```

Rows that are rejected go to a second file with the reason, so nothing disappears without trace.

## Normalisation

Host names are folded to lowercase, punycode is used when matching, and brackets and names are peeled away. The local part keeps its case, because the standard permits it to be significant, although almost no provider treats it that way. `--fold-local` lowercases it too when you know your audience.

## Duplicates

Exact duplicates after normalisation are merged, keeping the first row and filling its empty columns from later ones. Plus suffixes and dots in certain providers' addresses can point to one inbox. These are only reported as probable duplicates, since removing a tagged address may discard a choice the person made deliberately.

## Syntax

Checks follow the practical subset of the standard that real servers accept: one at sign, a local part within 64 characters and a domain with a dot and valid labels. Quoted local parts are technically legal and rejected by default with a distinct reason.

## Typos

A small table maps frequent misspellings of large providers to the intended domain. Suggestions are written to a column and never applied automatically, because some odd looking domains are real.

## Role and throwaway addresses

Addresses such as `info@` or `postmaster@` and domains known for disposable inboxes are marked, not removed. Whether to mail them is a policy decision that depends on the list.

## What it cannot do

It does not confirm that a mailbox exists. Probing servers for that is unreliable and often treated as abuse. `--mx` optionally checks that each domain has a mail record, using ordinary DNS lookups with a cache.

## Data handling

Everything runs locally and no address is transmitted except as a domain in a DNS query when that option is on. Logs contain counts and not addresses.

## Exit status

It exits 0 when it finishes, 1 if any row was rejected under `--strict` and 2 if the input could not be read. The summary shows totals by rejection reason, which tells you which form or import is producing the bad data.

## Character set problems

Exports from older mail clients are often Windows-1252, and a name with an accent can turn the whole line into mojibake. The input encoding is detected, reported and can be forced with `--encoding`.

## Repeatable runs

Results are deterministic and order preserving. That property matters when a cleaned list is reviewed by a second person, because the difference between two runs then shows only real changes to the source data.

## Installing

One script and the standard library are enough.
