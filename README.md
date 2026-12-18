# Concertje

Find concerts, gigs and festivals in Belgium and the Netherlands from a conversation with Claude, and keep
track of your own shows on Concertje.

## Install

On claude.ai, add it from the directory under **Customize > Plugins**. In Claude Code:

```
/plugin install concertje --marketplace kevinmeyvaert/concertje-claude-plugin
```

## Use it

Connect the Concertje connector from the plugin's Connectors tab and sign in with your Concertje
account. The sign-in screen has two switches, both on: **See your account** (the shows you go to, who
you follow) and **Make changes for you** (follow, mark shows). Switch either off
and Claude only gets what you left on.

Then ask what's on in a city or at a venue, whether an artist is touring here, or who plays a festival
when: "Any post-punk shows in Antwerp this weekend?" Claude searches Concertje and shows the concerts as
cards with the date, venue, ticket status and price, each linking to its page on concertje.be.

With your account, ask "What am I going to this month?" or "Put me down as going for Warhaus at the AB".
Claude also tells you which people you follow are going.

The `find-concerts` skill teaches Claude which tool to use for each question, how to pick Belgium or
the Netherlands, and to show the final list once.

## Data

The plugin sends your questions' search terms (artist, city, venue, genre, festival, dates) to Concertje
through ai.concertje.be, signed in with your Concertje account. What else it reaches depends on the
switches you left on:

- **See your account:** the shows you marked, the artists, venues and festivals you follow,
  people you follow going to the same show, and your private calendar link.
- **Make changes for you:** follow or unfollow artists, venues and festivals, and mark shows.

It can't buy tickets, and it can't delete your account or change your settings. Privacy policy:
<https://concertje.be/privacy>
