separate templates based on whether they are used online or not

This is one approach, but many people have several criteria for their different qubes and templates

There are always trade-offs and compromises, but Qubes OS helps us to limit their effects.

For example, we might consider:

online/offline/locally networked

trust levels of the data handled

the stability needed (visiting the forums is lower priority than having a working mouse!)

will the qube generate persistent data?

the need to be fully patched vs need for "exotic" or "fragile" features. This is an important compromise for your codecs. For me, it is in the Windows qubes I am forced to use. Keeping them in separate templates allows to give them a different update schedule.

the need to separate different tasks

how much inconvenience we can accept in exchange for more security

and many more.

Two templates may be enough - some people might have 10, 20, 100 (?)

It depends on your different activities, what kinds of data you have, what you must protect, and what you must protect them all from. Your threat model.



If you have disk space, you can have many templates. It depends how you want to compartmentalise. A more complicated example:

basic always working, always up-to-date, Fedora with few additions. For system qubes, for offline disposables to attach external media of different trust levels, etc.

a fully loaded one with applications for local use in app qubes.

a media one for disposable browsers and media viewing.

fully offline ones that are only used for stores of trusted data.

An almost empty email one, cannot open any files, no browser, uses disposables for all media, links, attachments.



