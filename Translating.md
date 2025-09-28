Translating
===========
Translations are managed via [Transifex](https://app.transifex.com/team-xonotic/xonotic/dashboard/).

Guidelines to get started translating are located [here](Translation-guidelines).

Translations are synced once a week from Transifex to the [xonotic-data.pk3dir](https://gitlab.com/xonotic/xonotic-data.pk3dir) git repository as well as in the opposite direction (may add new translatable strings or change the existing ones).

Translation guidelines and good practices
-----------------------------------------

-	[Translation guidelines](Translation-guidelines)
	-	[List of translation placeholders](List-of-translation-placeholders)
	-	[List of color codes](List-of-color-codes)
	-	[List of translation prefixes](List-of-translation-prefixes)
- [How to test your translations](Test-your-translations)

Implementation notes
--------------------
Some more technical info is in the data repo: [qcsrc/i18n-guide.txt](https://gitlab.com/xonotic/xonotic-data.pk3dir/blob/master/qcsrc/i18n-guide.txt), [qcsrc/lib/i18n.qh](https://gitlab.com/xonotic/xonotic-data.pk3dir/blob/master/qcsrc/lib/i18n.qh).

Syncing is done using a cron job: [misc/infrastructure/transifex.cron](https://gitlab.com/xonotic/xonotic/blob/master/misc/infrastructure/transifex.cron).
