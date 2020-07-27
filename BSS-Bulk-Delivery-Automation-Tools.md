We have some automation scripts that help facilitate some parts of the bulk delivery process. The full process is documented in [BSS + Brooklyn Packers Bulk Purchasing Overview](https://docs.google.com/document/d/10MZ1lXPuRpRP4xFVUtTqSzHoMpksDnGE0klz0K6Gm0o/edit).

You will probably know if you have been assigned one of these tasks, and this document exists to help you execute that. If you haven't been assigned one of these tasks, you might be in the wrong place. If you don't know why you're here, check the above process documentation to find out where you fit in.

The following scripts help make this bulk purchasing operation work, you may have been asked to run one of them.

Each of the scripts has meaningful `--help` text that explains its role in the process. To read that help text, see below.

* [generate-order-sheet.js](https://github.com/bedstuystrong/firebase-functions/blob/master/functions/scripts/generate-order-sheet.js)
* [email-bulk-delivery-volunteers.js](https://github.com/bedstuystrong/firebase-functions/blob/master/functions/scripts/email-bulk-delivery-volunteers.js)
* [check-bulk-order.js](https://github.com/bedstuystrong/firebase-functions/blob/master/functions/scripts/check-bulk-order.js)
* [email-bulk-shopping-volunteers.js](https://github.com/bedstuystrong/firebase-functions/blob/master/functions/scripts/email-bulk-shopping-volunteers.js)
* [generate-packing-slips.js](https://github.com/bedstuystrong/firebase-functions/blob/master/functions/scripts/generate-packing-slips.js)

In order to run any of the above, you must:
* Have `npm` and [`firebase-tools`](https://firebase.google.com/docs/cli#windows-npm) installed on your machine
* Install our repository's dependencies (in the `functions/` directory, run `npm install`)
* Have a `.runtimeconfig.json` file in the top level directory of your clone of this repo (if you don't have one, run `firebase functions:config:get > .runtimeconfig.json`)

To run any of the above scripts, assuming you have the appropriate configuration and dependencies installed, you should run something like this:

```
$ firebase emulators:exec "node functions/scripts/generate-order-sheet.js --help"
```

The firebase emulators will provide the script with the runtime environment it needs to access the data that are important to it. All of the above scripts have `--help` text that explains their function and role in the process, and on execution they all print the next step you should take after running them. Again, for the overall process, see [BSS + Brooklyn Packers Bulk Purchasing Overview](https://docs.google.com/document/d/10MZ1lXPuRpRP4xFVUtTqSzHoMpksDnGE0klz0K6Gm0o/edit)