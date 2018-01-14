The app-db panel lets you view the state of app-db at any epoch in time. It also lets you view the effects of any event that ran, by diffing app-db before, and after the event was processed.

## diffing {#diff}

re-frame-trace uses [clojure.data/diff](https://clojuredocs.org/clojure.data/diff) to show the changes to app-db before and after processing an event.