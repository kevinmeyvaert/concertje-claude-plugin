# Concertje

Find concerts, gigs and festivals in Belgium and the Netherlands from a conversation with Claude, and keep
track of your own shows and crews on Concertje.

## Install

On claude.ai, add it from the directory under **Customize > Plugins**. In Claude Code:

```
/plugin install concertje --marketplace kevinmeyvaert/concertje-claude-plugin
```

## Use it

Connect the Concertje connector from the plugin's Connectors tab and sign in with your Concertje
account. The sign-in screen has two switches, both on: **See your account** (the shows you go to, who
you follow and your crews) and **Make changes for you** (follow, mark shows, crews). Switch either off
and Claude only gets what you left on.

Then ask what's on in a city or at a venue, whether an artist is touring here, or who plays a festival
when: "Any post-punk shows in Antwerp this weekend?" Claude searches Concertje and shows the concerts as
cards with the date, venue, ticket status and price, each linking to its page on concertje.be.

With your account, ask "What am I going to this month?" or "Put me down as going for Warhaus at the AB".
After a going mark Claude says which crew friends are in too, and offers to start a crew or share an
invite link.

The `find-concerts` skill teaches Claude which tool to use for each question, how to pick Belgium or
the Netherlands, and to show the final list once.

## Data

The plugin sends your questions' search terms (artist, city, venue, genre, festival, dates) to Concertje
through ai.concertje.be, signed in with your Concertje account. What else it reaches depends on the
switches you left on:

- **See your account:** the shows you marked, the artists, venues and festivals you follow, your crews
  and their members' marks, and your private calendar link.
- **Make changes for you:** following and unfollowing, marking a show as going or interested, starting a
  crew, sharing its invite link, and inviting someone to a crew by e-mail, which Concertje then mails.

It can't buy tickets, and it can't delete your account or change your settings. Privacy policy:
<https://concertje.be/privacy>
