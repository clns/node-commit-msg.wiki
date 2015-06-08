These are the validation results performed on Jun 8 on all 
[angular/angular.js](https://github.com/angular/angular.js)'s 
6816 commits.

Summary:
- 4575/6816 valid/total (with warnings: 248)
- 68% success rate and 4% warnings

Command used:

```sh
node bin/validate github -c test/resources/angular --extra-config '{"references": {"alwaysCheck": "never"}}' angular/angular.js -t <token> -l 7000 1>angular-valid.txt 2>angular-invalid.txt
```

- [Valid Commits](#valid-commits)
- [Invalid Commits](#invalid-commits)

### Valid Commits

```
commit a69251ab55511d7e50a6f833b9f93540ed4b22c1
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-06-08T18:49:25Z

    docs(select): add note about breaking change with numeric values
    
    Closes #12052

commit c210ff5eaee4f5be8e1a508a1662c82c74f7d1f9
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-06-08T17:47:48Z

    docs($compile): correct what gets passed to ctrl argument
    
    Closes #11903

commit 9efb0d5ee961b57c8fc144a3138a15955e4010e2
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2015-06-06T19:49:01Z

    perf($compile): avoid jquery data calls when there is no data

commit 0e622f7b5bc3d5d0ab0fbc1a1bc69404bd7216d5
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2015-02-21T10:46:53Z

    fix(copy): do not copy the same object twice

commit 071be609275558f177cdb28d8f8891bd1805af1c
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-06-06T12:31:57Z

    docs($animateCss): fix a dangling link

commit a25aa5b5777d2331081b8d59ad85986bedaf86fd
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-06-06T11:36:17Z

    docs(input[number]): mention incompatibility with allowInvalid
    
    Closes #11390

commit df9c720d086088672ae7d16e24a401c5d0c6f7f7
Author: Josh Sherick <jsherick@umich.edu>
Date:   2015-06-05T20:01:47Z

    docs(tutorial/step0): display list correctly
    
    Two bullet points were indented causing the entire lines
    to be formatted as code by markdown.
    Decreased indentation level by one, as it seems this was not the intention.
    
    Closes #12035

commit 4fe141f7949f9957d82b2bc3f1a37a52206bdd74
Author: Will Fong <will@digitaldev.com>
Date:   2015-06-06T02:50:43Z

    docs(tutorial/index): add a "next step" sentence
    
    All the other pages have a "continue to next page" link
    at the bottom of the page. Keeps a nice reading flow.
    
    Closes #12038

commit 288225b0801aab0ad4d8dff81e27f68e55411fae
Author: qbzzt <qbzzt1@gmail.com>
Date:   2015-06-04T15:33:16Z

    docs(ngClass): add class 'has-error' to demonstrate hyphen use
    
    Modify the example, to show that, when using `ngClass`'s map syntax,
    hyphenated classes (e.h. such as those used by Bootstrap) must be enclosed
    in quotes.
    
    Closes #12027

commit e967abcd3080be3a1fc9c645fb94d411753bd633
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-06-05T20:29:27Z

    docs(CHANGELOG): add changes for 1.3.16

commit 2c3cd8126cad932bad807f6573f4e4d7a5f41121
Author: Igor Minar <igor@angularjs.org>
Date:   2015-06-05T05:15:25Z

    docs(http): add info about unique cookies and XSRF protection on shared domains
    
    Closes #12028

commit 41385f0afc654e87a9bc6caaf3d8f75ada8b8f72
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-06-04T20:44:54Z

    docs(*): improve accessibility of links
    
    Closes #7932

commit 500b0f6cdb977e9f8c9b8289a6ca5211370be5b0
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-06-04T20:30:47Z

    docs(guide/expressions): include filters in one-time binding examples
    
    Closes #8776

commit 40b27280ab73604f491c6241d35eeb045d600127
Author: Allan Bogh <ajbogh@allanbogh.com>
Date:   2015-05-04T22:40:45Z

    docs(ngAria): clarify which module to include for ngAria
    
    Closes #11802

commit b73c64e2fbd8be8361aa8abae8c80dfed2208b91
Author: Kevin Huang <kevhuang@users.noreply.github.com>
Date:   2015-03-28T06:47:01Z

    docs(guide/Conceptual Overview): remove text from in-page anchor tags
    
    The in-page anchor tags that serve as bookmarks for information about views and models have
    visible text content that unintentionally makes them seem like clickable links navigating to
    other parts of the page or to entirely different pages.
    
    Closes #11450

commit 25d731e9b0df1637d3221019f388eb682dbcb29a
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2015-06-04T07:55:07Z

    docs(orderBy): fix JSCS trailing whitespace error

commit 15da7cc3dca46a8977ff29599ed13cd6a3ed3b60
Author: Robert Jenks <rjenks@universalbits.com>
Date:   2015-05-29T18:51:25Z

    docs(orderBy): improve sorting behaviour and move logic into the controller
    
    Improve the sorting behaviour in the 2nd example: Clicking on an unsorted
    column sorts in ascending order, while clicking on a sorted column sorts
    in descending order. Also, add a simple sort indicator.
    
    Closes #11981

commit 34a6da24c17356d4ffc70aec3f621a140a9a61ab
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-06-02T12:50:57Z

    fix(ngOptions): do not watch properties starting with $
    
    Expressions that compute labels and track by values for ngOptions were
    being called for properties, that start with $ even though those properties
    were being ignored as options.
    
    Closes #11930
    Closes #12010

commit bb15d414c61b05f8991b1fd806eaf6dfd1520e49
Author: Dominick <dguzzo@gmail.com>
Date:   2015-05-09T20:06:32Z

    docs(guide/Modules): simple grammar fix
    
    the module consist of… --> the module consists of…
    
    Closes #11843

commit f056036a4a0ed2ee8e6ec572a9773a6476a93e44
Author: Dominick <dguzzo@gmail.com>
Date:   2015-05-14T18:29:42Z

    docs(guide/security): remove errant word
    
    Closes #11870

commit a055762027c597d658d919db52799059c6bfa71c
Author: Dominick <dguzzo@gmail.com>
Date:   2015-05-14T18:12:03Z

    docs(guide/i18n): grammar fix
    
    contraction "it's" --> possessive "its"

commit 82d38e4453f15e88ee4f20548068e7d754d37966
Author: Dominick <dguzzo@gmail.com>
Date:   2015-05-14T06:53:40Z

    docs(guide/Using $location): format parameter name
    
    Format parameter name as code. (It's used elsewhere in this doc page in code examples, as code itself.)
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 6a743f0b5b913cd5933076c5bbe4db7b360331a5
Author: Steve Mao <stevemao@users.noreply.github.com>
Date:   2015-05-14T07:22:38Z

    docs(ngModelOptions): make object notation style consistent
    
    There is a space before and after `{` and `}` for most of the objects throughout the docs.
    
    Closes #11871

commit 31f6f76291f8768af961f94d17cd0d20598077dc
Author: shoja <shore.james@gmail.com>
Date:   2015-05-14T18:55:13Z

    docs($httpBackend): correct typo
    
    docs($httpBackend): correct typo
    
    Correct "send" to "sent".
    
    Closes #11876

commit a2b5a5ed5ffff106a8a249f8a8801cbd4cd844b9
Author: David Eriksson <david+github@2good.nu>
Date:   2015-05-18T19:48:02Z

    docs($cookiesProvider): escape HTML
    
    Escape the "base" HTML element so it will be displayed in the online documentation.
    
    Closes #11897

commit 1d41e8a975d6a35d2bf56647567c054387a9d763
Author: Boris Cherny <boris@performancejs.com>
Date:   2015-05-22T23:58:01Z

    docs(ngRepeat): document that track by must be the last expression
    
    this is a point of confusion that's not well documented. see #5520
    
    Closes #11934

commit e17f85cc5b5ebc8be5c5551729549590324d5d64
Author: Yuriy Bash <yuriybash@gmail.com>
Date:   2015-06-03T03:39:00Z

    docs(ngMessages): fix spelling error
    
    Closes #12019

commit d7dc14dc0cdeb9c187d227e19acc8aca7df9d740
Author: Steven Easter <seaster@levelsbeyond.com>
Date:   2015-06-01T16:19:28Z

    fix(ngOptions): use reference check only when not using trackBy
    
    Change the check on changed value for ngOptions to ensure that a reference check is only done
    when trackBy is not used.  Previously, if trackBy was being used but the values of the objects were
    equal a reference check was then used which would cause the check to be true if the objects had
    different memory references but the values were equal.  This can cause issues with forms being
    marked dirty when the value of the model as not actually changed.
    
    Closes #11936
    Closes #11996

commit 578fa019b30ebdb81fcdbb958d572eff98af0f29
Author: Henry Zhu <hi@henryzoo.com>
Date:   2015-06-01T12:41:49Z

    chore(jscs): remove .jscs.json.todo, rename config to .jscsrc
    
    Closes #11993

commit 3c9096efb464884b1eafcdd6db3c25ad7cd54f36
Author: Michal Miszczyszyn <michal@mmiszy.pl>
Date:   2015-05-13T14:23:27Z

    test(ngAria): test that aria-hidden/disabled are always "true" or "false"
    
    Previously, when using ngAria with the ng-hide directive,
    and the value passed to ng-hide was not boolean,
    the aria-hidden attribute was set to this non-boolean value.
    
    Closes #11865
    Closes #11998

commit 59273354b57dd8d1ad2cd2f4740ffa8923e480f9
Author: Fred Sauer <fredsa@google.com>
Date:   2015-03-18T20:57:08Z

    fix(ngAria): ensure boolean values for aria-hidden and aria-disabled
    
    aria-hidden should mirror the boolean representation of their ng-*
    counterpart (ng-show, ng-hide) instead of their actual value. Same
    applies to aria-disabled and ng-disabled
    
    Closes #11365

commit f67204794e85d5f4d33a5d1f9ae223be33c3533d
Author: Xavier Haniquaut <xavhan@hotmail.com>
Date:   2015-06-01T12:52:17Z

    docs(migration): fix minor typo
    
    Closes #11994

commit b6389eedda4f24cf23d994fc22f030067c4ab13d
Author: Wenhua Zhao <whzhao@gmail.com>
Date:   2015-05-07T22:07:01Z

    chore(injector): avoid invoking noop

commit 351fe4b79c50a45a11af2fcd2aa7b6fd3b70058d
Author: Vladimir Lugovsky <lugovsky.v@gmail.com>
Date:   2015-05-07T11:53:43Z

    feat($compile): show module name during multidir error
    
    Show module name if possible when multidir error happens.
    
    Closes #11775

commit d19504a179355d7801d59a8db0285a1322e04601
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2015-05-31T20:26:31Z

    fix($parse): set null reference properties to `undefined`
    
    When there is an expression of the form `true && a.b` and where `a == null`, then set
    the value of `true && a.b` to `undefined`.
    
    Closes #11959

commit e5e871fe1ae4dadd6b0c04d1bd48f8d70e5074c2
Author: Jeff Lee <leejeffc@gmail.com>
Date:   2015-05-27T23:40:48Z

    docs(ngAnimate): fix typo
    
    Closes #11957

commit 90fa884f94424ad0af3e28b1ad8b8c75b120b3de
Author: Ron Tsui <vokoshyv@users.noreply.github.com>
Date:   2015-05-28T05:28:16Z

    docs(README): improve unusual phrasing
    
    Closes #11958

commit 80b9018f291134418e9039733bfcd64361045372
Author: Yi EungJun <eungjun.yi@navercorp.com>
Date:   2015-05-28T10:11:08Z

    docs(guide/Directives): use more standard `data-ng-model` in example
    
    Use data-ng-model instead of data-ng:model which is accepted for legacy reason.
    The next "Normalization" section is saying:
    
    > Best Practice: Prefer using the dash-delimited format (e.g. ng-bind for
    > ngBind). If you want to use an HTML validating tool, you can instead use the
    > data-prefixed version (e.g. data-ng-bind for ngBind). The other forms
    > shown above are accepted for legacy reasons but we advise you to avoid
    > them.
    
    Closes #11960

commit f6ac226c8bf7a0b9627634637b43b52b5e01f827
Author: Daniel <daniel.hernandez.zafra@gmail.com>
Date:   2015-05-28T12:31:54Z

    docs(numberFilter): update to match handling of null and undefined
    
    This changed in 2ae10f67fcde3e172f695956301ef796b68a50c2, where null and
    undefined are passed through.
    
    Closes #11963

commit 2d223808733597516ead0e90f47e167ccb7cd629
Author: Michael Watts <hello@michaelwatts.me>
Date:   2015-05-28T19:38:26Z

    docs(guide/Scopes): capitalisation of word `scope`
    
    Closes #11970

commit 7c49d9986fdfc6a27615414b4724dd370adc74aa
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-06-01T06:48:21Z

    docs(README.closure.md): clarify sentence
    
    Closes #11979

commit 5d68c763e241e6e5caae07f9bc9d06cab325c08c
Author: Tero Parviainen <tero@teropa.info>
Date:   2015-05-30T05:15:40Z

    refactor($compile): remove unused elementTransclusion argument
    
    Remove the unused elementTransclusion argument from createBoundTranscludeFn.
    Also remove the nodeLinkFn.elementTranscludeOnThisElement attribute, which
    becomes unnecessary.
    
    Closes #9962
    Closes #11985

commit 291d7c467fba51a9cb89cbeee62202d51fe64b09
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-27T00:33:06Z

    docs(CHANGELOG): add changes for 1.4.0

commit 72edd4dff931c644eecb8f0d1c878dc839c76947
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-26T20:35:39Z

    fix($animate): ignore invalid option parameter values
    
    Prior to this fix there was another patch that threw an exception if the
    provided options value was not of an object type. While this is correct
    in terms of logic, it caused issues with plugins and tools that are
    designed to work with multiple version of Angular. This fix ensures that
    these plugins work since an invalid options value is ignored by
    `$animate`.
    
    Closes #11826

commit 0fc58516f4e92a46f6d445421c1f04ff9729c549
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-23T18:41:53Z

    test(matchers): fix "not" string for `toHaveClass` matcher

commit e0e1b5208767dd62f5586fdc607cb2e31dac9516
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-11T20:29:12Z

    fix($animateCss): ensure that custom durations do not confuse the gcs cache
    
    Closes #11723
    Closes #11852

commit 19ec9936fe2ab272d6df42854fb4af57419476c1
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2015-05-22T14:07:54Z

    docs(ngPattern): add note about using the `g` flag
    
    Add a note to point out that using the `g` flag on the validation RegExp,
    will cause each search to start at the index of the last search's match,
    thus not taking the whole input value into account.
    
    Closes #11917
    Closes #11928

commit 213c2a703293ee0af8229dde2b608687cd77ccfa
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-20T00:14:50Z

    fix(ngAnimate): ensure nested class-based animations are spaced out with a RAF
    
    Prior to this fix any nested class-based animations (animations that are
    triggered with addClass/removeClass or ngClass) would cancel each other
    out when nested in DOM structure. This fix ensures that the nested
    animations are spaced out with sequenced RAFs so that parent CSS classes
    are applied prior to any ancestor animations that are scheduled to run.
    
    Closes #11812

commit 3545abfc310b79964c86fe37411f41e61400626c
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-05-20T19:00:01Z

    chore(test): update protractor to 2.1

commit 3a3db690a16e888aa7371e3b02e2954b9ec2d558
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-07T19:33:39Z

    fix(ngAnimate): class-based animations must not set addClass/removeClass CSS classes on the element
    
    With the abstraction system that ngAnimate uses, $animateCss internally
    sets the provided `event` as a CSS class on the element. In this
    situation the `addClass` and `removeClass` events on the element as a
    CSS class. This should not happen with class-based animations and this
    feature is unnecessary and has now been removed.
    
    Closes #11810

commit 2327f5a0a7e018a9b03aefabe1fbd0c9330e2eeb
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-18T18:55:29Z

    fix(ngAnimate): ensure that repeated structural calls during pre-digest function
    
    Prior to this fix if `$animate.enter()` or `$animate.leave()` was called
    before a digest was issued then the element may not be cancelled early
    enough. This fix ensures that the previous structural animation is
    cancelled immediately when a follow-up animation is kicked off.
    
    Closes #11867

commit 718ff84405558ac64402e1fca5caefd7d307ea1e
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-18T22:07:32Z

    fix(ngAnimate): ensure that cancelled class-based animations are properly cleaned up
    
    Prior to this fix if the same CSS class was added and removed quickly
    then the element being animated would be left with a stale cache of the
    cancelled out animation. This would then result in follow-up animations
    being added to the previous animation which would then never run. A
    stale cache was to blame for that. This patch takes care of this issue.
    
    Closes #11652

commit 1b0d0fd8d00b42dffd798845fe0947d594372613
Author: Gonzalo Ruiz de Villa <gonzalo.ruizdevilla@adesis.com>
Date:   2015-05-01T15:54:40Z

    feat(filterFilter): allow array like objects to be filtered
    
    Throw error if filter is not used with an array like object.
    
    Closes #11782
    Closes #11787

commit 4090491c73910c169d4fba0494a4e26b45dca7ec
Author: Craig Warren <craigwarren.tkd@gmail.com>
Date:   2015-05-14T15:49:23Z

    fix(select): prevent unknown option being added to select when bound to null property
    
    If a select directive was bound, using ng-model, to a property with a value of null this would
    result in an unknown option being added to the select element with the value "? object:null ?".
    This change prevents a null value from adding an unknown option meaning that the extra option is
    not added as a child of the select element.
    
    Since select (without ngOptions) can only have string value options then `null` was never a
    viable option value, so this is not a breaking change.
    
    Closes #11872
    Closes #11875

commit 5b182505948bf69b1516879cc3eb090caa900613
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-18T21:03:14Z

    docs(select): provide more info and example about non-string options
    
    See #11890

commit f26fc26f6ea283b2fc5ddb18627b13850de2663e
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-18T17:45:37Z

    fix($animate): accept unwrapped DOM elements as inputs for enter + move
    
    Prior to this fix the $animate.enter() and $animate.move() events caused
    an error when a parent or after element was provided that was not
    already wrapped as a jqLite element. This patch ensures that both
    wrapped and unwrapped DOM nodes are allowed.
    
    Closes #11848

commit d9bf6e3ea5dd734ff0e5e08a54d0378617fadecc
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-05-11T17:26:59Z

    docs(migration): general style improvements
    
    Closes #11849

commit f7a4b48121ed2b04af89bd2b754f500d1872360d
Author: Max Thyen <mwthyen@gmail.com>
Date:   2015-04-30T02:28:26Z

    fix($http): do not modify the config object passed into $http short methods
    
    Update $http's createShortMethods and createShortMethodsWithData
    to extend an empty object instead of the passed-in config.
    Previously, since $http was extending the passed-in config,
    the changes to the config object persisted even after the call to $http's
    get/post/etc. returned. This causes unexpected behavior if that
    config object is reused in subsequent calls to $http.
    The existing test in httpSpec was not properly testing this situation.
    
    Closes: #11764

commit 98048678dc7d1b5ea549e2e43e6e27870bb60a31
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-12T09:40:30Z

    docs(error//nocb): add error doc for invalid parameter

commit 9bb4d6ccbe80b7704c6b7f53317ca8146bc103ca
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-11T21:08:38Z

    fix(ngAnimate): throw an error if a callback is passed to animate methods
    
    As of bf0f5502b1bbfddc5cdd2f138efd9188b8c652a9 (released in 1.3.0) it is no longer
    valid to pass a callback to the following functions: `enter`, `move`, `leave`, `addClass`,
    `removeClass`, `setClass` and `animate`.
    
    To prevent confusing error messages, this change asserts that this parameter is
    not a function.
    
    Closes #11826
    Closes #11713

commit 64c66d0eea11b575d2a71d00c70cfc5be12cd450
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-11T19:03:49Z

    fix(ngAnimate): ensure anchored animations remove the leave element at correct time
    
    Due to a mismatch of where the `options.domOperation` value was stored,
    the element involved in the `leave` animation for an anchored animation
    session was not removed as soon as the leave animation ended. This
    resulted in a pending element persisting within the DOM until all
    animations involved in the associated anchor animation were complete.
    This patch fixes this issue.
    
    Closes #11850

commit 13e38db7a3ff4cf9e4babba72348248bc5d351c2
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-12T18:52:36Z

    docs(CHANGELOG): update to 1.4.0-rc.2

commit 0681a5400e4150a961f9c8651e55623ca23b0cc2
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-25T13:39:14Z

    feat(ngAnimate): ensure JS animations recognize $animateCss directly
    
    JS Animations now recognize the response object returned from a call to
    `$animateCss`. We can now setup our JS animation code to fully rely on
    $animateCss to take charge without having to call the doneFn callback on
    our own.
    
    ```js
    // before
    .animation('.my-css-animation', function($animateCss) {
      return {
        enter: function(element, doneFn) {
          var animator = $animateCss(element, {
            event: 'enter',
            structural: true,
            from: { background: 'red' },
            to: { background: 'blue' }
          });
          animator.start().done(doneFn);
        }
      };
    });
    
    // now
    .animation('.my-css-animation', function($animateCss) {
      return {
        enter: function(element) {
          return $animateCss(element, {
            event: 'enter',
            structural: true,
            from: { background: 'red' },
            to: { background: 'blue' }
          });
        }
      };
    });
    ```

commit d5683d21165e725bc5a850e795f681b0a8a008f5
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-25T13:11:51Z

    fix($animateCss): ensure that an object is always returned even when no animation is set to run
    
    Before in RC0 and RC1 $animateCss would not return anything if a
    CSS-based animation was not detected. This was a messy API decision
    which resulted in the user having to have an if statement to handle the
    failure case. This patch ensures that an animator object with the start()
    and end() functions is always returned. If an animation is not detected
    then the preperatory CSS styles and classes are removed immediately and
    the element is cleaned up, however a "dump" animator object is still
    returned which allows for callbacks and promises to be applied.
    
    The returned object now also contains a `valid` property which can be
    examined to determine whether an animation is set to run on the element.
    
    BREAKING CHANGE: The $animateCss service will now always return an
    object even if the animation is not set to run. If your code is using
    $animateCss then please consider the following code change:
    
    ```
    // before
    var animator = $animateCss(element, { ... });
    if (!animator) {
      continueApp();
      return;
    }
    var runner = animator.start();
    runner.done(continueApp);
    runner.then(continueApp);
    
    // now
    var animator = $animateCss(element, { ... });
    var runner = animator.start();
    runner.done(continueApp);
    runner.then(continueApp);
    ```

commit e6d053de0993c0d38de46ad8a9c6760537316430
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-06T23:14:24Z

    fix(ngAnimate): rename `ng-animate-anchor` to `ng-anchor`
    
    BREAKING CHANGE: if your CSS code made use of the `ng-animate-anchor`
    CSS class for referencing the anchored animation element then your
    code must now use `ng-anchor` instead.

commit e0014002370278778077d0612f9fab6beb80d07a
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-06T23:10:43Z

    fix(ngAnimate): ensure that shared CSS classes between anchor nodes are retained
    
    This patch ensures that all of the CSS classes that exist on both
    anchor nodes (the nodes that contain a `ng-animate-ref` attribute)
    are not removed from the cloned element during the anchor animation.
    (Previously the `in` animation would accidentally remove the CSS
    classes of the first element.)
    
    Closes #11681

commit 1002b80a6fb5d98c424a01330234276d65d93c0b
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-05T04:41:34Z

    fix(ngAnimate): prohibit usage of the `ng-animate` class with classNameFilter
    
    Since ngAnimate uses the `ng-animate` CSS class internally to track
    state it is better to keep this as a reserved CSS class to avoid
    accidentally adding / removing the CSS class when an animation is
    started and closed.
    
    BREAKING CHANGE: partially or fully using a regex value containing
    `ng-animate` as a token is not allowed anymore. Doing so will trigger a
    minErr exception to be thrown.
    
    So don't do this:
    
    ```js
    // only animate elements that contain the `ng-animate` CSS class
    $animateProvider.classNameFilter(/ng-animate/);
    
    // or partially contain it
    $animateProvider.classNameFilter(/some-class ng-animate another-class/);
    ```
    
    but this is OK:
    
    ```js
    $animateProvider.classNameFilter(/ng-animate-special/);
    ```
    
    Closes #11431
    Closes #11807

commit 7bb01bae72bc51fef3533f41bf69c29bc2719c62
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-05T04:20:10Z

    docs(ngAnimate): add docs for the usage of the `ng-animate` CSS class

commit f7e9ff1aba9ed70835c084e6e154f6b0bf9c3a19
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-04T23:56:45Z

    fix(ngAnimate): ensure that the temporary CSS classes are applied before detection
    
    Prior to 1.4 the `ng-animate` CSS class was applied before the CSS
    getComputedStyle detection was issued. This was lost in the 1.4
    refactor, however, this patch restores the functionality.
    
    Closes #11769
    Closes #11804

commit f7b999703f4f3bdaea035ce692f1a656b0c1a933
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2015-05-05T22:58:51Z

    fix(ngClass): add/remove classes which are properties of Object.prototype
    
    Previously, ngClass and ngAnimate would track the status of classes using an ordinary object.
    This causes problems when class names match names of properties in Object.prototype, including
    non-standard Object.prototype properties such as 'watch' and 'unwatch' in Firefox. Because of
    this shadowing, ngClass and ngAnimate were unable to correctly determine the changed status
    of these classes.
    
    In orderto accomodate this patch, some changes have been necessary elsewhere in the codebase,
    in order to facilitate iterating, comparingand copying objects with a null prototype, or which
    shadow the `hasOwnProperty` method
    
    Summary:
    
    - fast paths for various internal functions when createMap() is used
    - Make createMap() safe for internal functions like copy/equals/forEach
    - Use createMap() in more places to avoid needing hasOwnProperty()
    
    R=@matsko
    
    Closes #11813
    Closes #11814

commit b2ae35cd2c30edbb35a83f66994dad77ea1cc3fd
Author: Kent C. Dodds <kent+github@doddsfamily.us>
Date:   2015-04-23T18:18:51Z

    docs(error/nonassign): add optional binding example
    
    Closes #11701

commit 64d05180a667e586328fbdbd328889d3b003571d
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-29T17:53:31Z

    fix(ngAnimate): ensure that all jqLite elements are deconstructed properly
    
    Prior to this fix if a form DOM element was fed into parts of the
    ngAnimate queuing code it would attempt to detect if it is a jqLite
    object in an unstable way which would allow a form element to return an
    inner input element by index. This patch ensures that jqLite instances
    are properly detected using a helper method.
    
    Closes #11658

commit b5a9053ba33d48db2482ca6736d1fcae8b33d0f8
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-01T09:52:20Z

    fix(ngOptions): ensure that tracked properties are always watched
    
    Commit 47f9fc3e70bc361e8c11fe68dc3ec4489238efb3 failed to account for changes to
    the tracked value of model items in a collection where the select was `multiple`.
    
    See https://github.com/angular/angular.js/pull/11743#discussion_r29424578
    
    Closes #11784

commit db20b830fc6074a00dc11d3f47d665c55e8bb515
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-04T17:54:19Z

    fix(core): ensure that multiple requests to requestAnimationFrame are buffered
    
    IE11 (and maybe some other browsers) do not optimize multiple calls to
    rAF. This code makes that happen internally within the $$rAF service
    before the next frame kicks in.
    
    Closes #11791

commit 2aacc2d622893e05eb94b3974d562e681cc3a17f
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-05-04T23:08:30Z

    fix(ngAnimate): ensure animations are not attempted on text nodes
    
    With the large refactor in 1.4.0-rc.0, the detection code failed to
    filter out text nodes from animating. This fix ensures that now properly
    happens.
    
    Closes #11703

commit bab474aa8b146f6732857c3af1a8b3b010fda8b0
Author: Vladimir Lugovsky <lugovsky.v@gmail.com>
Date:   2015-04-30T13:02:59Z

    fix($compile): ensure directive names have no leading or trailing whitespace
    
    Closes #11397
    Closes #11772

commit f2c94c61d1e5c8a2985b4a5dd310e1f70b8f4833
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-05T19:44:59Z

    style($http): add missing semi-colon

commit 2420a0a77e27b530dbb8c41319b2995eccf76791
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2015-04-17T15:05:53Z

    fix($httpParamSerializerJQLike): follow jQuery logic for nested params
    
    Closes #11551
    Closes #11635

commit 9711e3e10e240f2e162c215aa80b94c4bdf98f45
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-05T19:17:27Z

    docs(guide/i18n): fix internal link to `MessageFormat Extensions` section

commit ae826b007c22b5829b0179687fdbdb67cf5f9073
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-05T19:01:26Z

    docs(angular.element): clarify when jquery must be loaded for Angular to use it
    
    Closes #3716

commit 2ea23e06850bcd9d5f0dbc603091cfb9156f1815
Author: Nick Anderson <nick.anderson@meyouhealth.com>
Date:   2015-04-29T18:09:14Z

    test(ngRepeat): fix test setup for `ngRepeat` stability test
    
    The repeated template contained `{{key}}:{{val}}` but the repeat expression
    was `"item in items"`, so `key` and `val` were not actually available.
    
    The tests were passing anyway, since they did not rely upon the actual
    text content of the template.
    
    Closes #11761

commit f1663088c3d75801a37a8b8dc031779b15dc9ba9
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-05T18:54:15Z

    docs($location): fix trailing whitespace
    
    Closes #11741
    Closes #11744

commit 426a5ac0547109648e5c5e358f668c274a111ab2
Author: Rich Snapp <rich@needle.com>
Date:   2015-04-07T19:46:55Z

    fix(jqLite): check for "length" in obj in isArrayLike to prevent iOS8 JIT bug from surfacing
    
    Closes #11508

commit 6874cca1589a2a4c28f3caa036897c70e57763ef
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-05T13:57:51Z

    docs($injector): add array annotation to all injectable parameters
    
    Closes #11507

commit 34c1a68fa8d52caa2cc9b01bd2cd2b94e8934a4e
Author: Kevin Brogan <kevin@brogan.ca>
Date:   2015-04-03T23:35:37Z

    docs($provide): add array annotation type to $provide.decorator parameter
    
    The $provide.decorator function, as per the documentation, "is called using
    the auto.injector.invoke method and is therefore fully injectable."
    
    The current @param contradicts this by stating that only a functions may
    be used as an argument.
    
    Closes #11507

commit 1268b17bc1ec2ee0118effa871fe620b72968cd8
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-01T20:36:05Z

    test(ngOptions): remove unnnecessary var

commit ae98dadf6dca3313746f42a441c7659654dd9d50
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-05-01T20:21:26Z

    fix(ngOptions): ensure label is watched in all cases
    
    Closes #11765

commit a2a684fe24a364fafb10736a9a70e4d55399e736
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-04-30T20:21:30Z

    docs(changelog): wrap jqLite example containing html with code block
    
    This prevents the markdown parser from garbling the input and putting
    out broken html.
    
    Closes #11778
    Fixes #11777
    Fixes #11539

commit 40e00cdf34883219389ed1a84f0d54b37a71d7a9
Author: Kent C. Dodds <kent+github@doddsfamily.us>
Date:   2015-04-30T22:19:59Z

    docs(ngJq): update to indicate common pitfall
    
    change docs for ngJq so it mentions that the placement of the directive is important with regards to the angular script.
    
    Closes #11779
    Closes #11780
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit dfa722a8a6864793fd9580d8ae704a06d10b5509
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-04-30T12:14:46Z

    fix(ngOptions): iterate over the options collection in the same way as `ngRepeat`
    
    In `ngRepeat` if the object to be iterated over is "array-like" then it only iterates
    over the numerical indexes rather than every key on the object. This prevents "helper"
    methods from being included in the rendered collection.
    
    This commit changes `ngOptions` to iterate in the same way.
    
    BREAKING CHANGE:
    
    Although it is unlikely that anyone is using it in this way, this change does change the
    behaviour of `ngOptions` in the following case:
    
    * you are iterating over an array-like object, using the array form of the `ngOptions` syntax
    (`item.label for item in items`) and that object contains non-numeric property keys.
    
    In this case these properties with non-numeric keys will be ignored.
    
    ** Here array-like is defined by the result of a call to this internal function:
    https://github.com/angular/angular.js/blob/v1.4.0-rc.1/src/Angular.js#L198-L211 **
    
    To get the desired behaviour you need to iterate using the object form of the `ngOptions` syntax
    (`value.label` for (key, value) in items)`).
    
    Closes #11733

commit cc961888cd4d37b112864db69486bc83daea7010
Author: Leonardo Braga <leonardo.braga@gmail.com>
Date:   2015-04-02T00:58:52Z

    docs(ngModel): improve formatting of `$modelValue`
    
    Closes #11483

commit 7a04968673228e3d0afa957a271add6934a6cafc
Author: Jeff Wesson <jeff@jeffwesson.com>
Date:   2015-04-14T00:43:58Z

    docs(form): replace obsolete tt element
    
    Removes the [**obsolete** HTML Teletype Text Element `<tt>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/tt)
    and replaces it with [`<code>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/code).
    This adds more semanticity and is part of the [HTML5 specification](http://www.w3.org/TR/html5/text-level-semantics.html#the-code-element).
    
    Closes #11570
warning (3,100): Lines 1, 3 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit f2f9843ea8dea803a7c48b1ed22a6be929e87f35
Author: Steve Mao <stevemao@users.noreply.github.com>
Date:   2015-04-21T01:04:16Z

    docs(ngCloak): remove information for ie7
    
    IE7 is not supported. Also change `#template2` text to `'world'`.
    
    Closes #11661

commit 7d57961b636a742dd0c923515443b9a808fa1061
Author: Ron Tsui <vokoshyv@users.noreply.github.com>
Date:   2015-04-22T04:09:47Z

    style(docs): improve formatting in code comment
    
    Closes #11674

commit 477e4047f73052e754d317789d1409db3542efe3
Author: thatType <thattype@users.noreply.github.com>
Date:   2015-04-23T02:14:10Z

    docs(contribute): transpose "however" and "it's"
    
    Transpose "however" and "it's" on line 156 for slightly better readability
    
    Closes #11686

commit b35e7447912dbf7791c9243033600a2830895975
Author: Ryan Atkinson <rjatkinson2@gmail.com>
Date:   2015-04-30T05:57:16Z

    docs(ngAnimate): fix typo in 'greetingBox' directive
    
    Closes #11766
    Closes #11747

commit d83bddcb79e86dfb0b31146d1f0379a318402538
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-04-29T16:47:48Z

    chore(docs): include attribute type in directive usage
    
    Closes #11415

commit 5db6709f8dd7924164911e5c45f80ca170faf9a2
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-04-29T13:43:05Z

    chore(utils.js): only set maximum stack size on non-win32 machines
    
    Closes #4831

commit f3b393258e14e8c6be43ce4c2041926c698cabb7
Author: Brent Dearth <brent@pedago.com>
Date:   2015-04-29T14:39:46Z

    docs(select): remove obsolete ngOptions equality check comments

commit 47f9fc3e70bc361e8c11fe68dc3ec4489238efb3
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-04-28T11:09:25Z

    fix(ngOptions): use watchCollection not deep watch of ngModel
    
    Using a deep watch caused Angular to enter an infinite recursion in the
    case that the model contains a circular reference.  Using `$watchCollection`
    instead prevents this from happening.
    
    This change means that we will not re-render the directive when there is
    a change below the first level of properties on the model object. Making
    such a change is a strange corner case that is unlikely to occur in practice
    and the directive is not designed to support such a situation. The
    documentation has been updated to clarify this behaviour.
    
    This is not a breaking change since in 1.3.x this scenario did not work
    at all. Compare 1.3.15: http://plnkr.co/edit/zsgnhflQ3M1ClUSrsne0?p=preview
    to snapshot: http://plnkr.co/edit/hI48vBc0GscyYTYucJ0U?p=preview
    
    Closes #11372
    Closes #11653
    Closes #11743

commit 74eb17d7c8232f72f134bf2546f10fed7234d276
Author: Mike Calvanese <mfcalvanese@gmail.com>
Date:   2015-02-06T17:26:54Z

    fix(ngTouch): check undefined tagName for SVG event target
    
    When target click element is an SVG, event.target.tagName and event.target.blur are undefined in Chrome v40 on iOS 8.1.3
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 6c632d9cb05d55be5b56f876aabe348821d87145
Author: Logesh Paul <logeshpaul@gmail.com>
Date:   2015-03-22T16:05:51Z

    docs(*): definition list readability improvement
    
    Closes #11398
    Closes #11187

commit 4089f538c330dbb9c26c73154d575fae02d43a24
Author: Bruno Coelho <bcs.cin@gmail.com>
Date:   2015-04-18T23:59:32Z

    docs(guide/Scopes): remove unnecessary parenthesis
    
    Closes #11645

commit 03d4bbc16f620d13ac509ab93cabbc77bbfc3f59
Author: cexbrayat <cedric@ninja-squad.com>
Date:   2015-04-19T01:39:35Z

    docs(ngJq): fix directive usage

commit 6d07005b18a0797d9b574e917dfa46e7ea38f301
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2015-04-27T19:14:30Z

    chore(docs): don't use Chrome Frame
    
    Chrome Frame has stopped development with Chrome 32 release; we shouldn't rely
    on it in the docs.
    
    Closes #11742

commit 266bc6520ba4d188dbc949643def102604f98905
Author: Jaco Pretorius <jdjpretorius@gmail.com>
Date:   2015-03-18T18:36:14Z

    feat($resource): include request context in error message
    
    include the request context (method & url) in badcfg error message
    
    Closes #11363

commit f0dd7c03746330027a9e6df8acc5cfe06d7d0cc3
Author: micellius <micellius@gmail.com>
Date:   2015-04-26T12:28:16Z

    docs(CHANGELOG): change name for 1.4.0-rc.1
    
    Align version name for 1.4.0-rc.1 to be compliant with version naming convention:
    Sartorial Chronography => sartorial-chronography
    
    Closes #11732

commit f0b88e047ed52c08fa48144ee46c05cff2aa4ede
Author: Adrian-Catalin Neatu <w3apps@gmail.com>
Date:   2015-04-27T12:09:01Z

    docs(guide/Migrating from Previous Versions): spelling mistake
    
    Closes #11739

commit ef2435d176e1eb30a8c82a73cff58bfb61cf6d45
Author: Emmanuel DEMEY <demey.emmanuel@gmail.com>
Date:   2015-04-27T13:12:16Z

    docs(guide/Accessibility): remove an extra "a" in the A11Y doc
    
    Closes #11740

commit 95521876eb9eb330548b0549f0cfe22a26d88f6e
Author: Mike Calvanese <mfcalvanese@gmail.com>
Date:   2015-02-05T22:40:35Z

    fix(ngTouch): don't prevent click event after a touchmove
    
    Remove the touchmove handler so that resetState is not called on touchmove.
    The touchend event handler already prevents the click from being triggered
    if the distance moved exceeds the MOVE_TOLERANCE, so detection of touchmove
    is not needed. Previously, because of resetState on touchmove, the click would
    not be triggered even if the event coordinates changed by only 1px or 2px,
    which seems to be very common for taps on mobile browsers.
    
    Closes #10985

commit 4eb16ae4b7f39b2af5339e2fddda80b4429bf591
Author: Kent C. Dodds <kent+github@doddsfamily.us>
Date:   2015-04-24T14:05:36Z

    docs($q): improve documentation of promises that resolve with another promise
    
    Adds short explanation of promise chaining and a link for further explanation.
    
    Closes #11708
    Closes #11712

commit c10b249e3d08b3bf27a871138d7f587a46b244cb
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-24T18:26:10Z

    docs(CHANGELOG): add changes for 1.4.0-rc.1

commit d97b6587973aac4249b43d9d76fb6d61fcccdf19
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-14T21:26:03Z

    docs(ngAnimate): add docs for animation anchoring

commit 90e424b206239e261024e8ef7fcac762236cd8b7
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-23T22:42:28Z

    fix($animateCss): ensure that rAF waiting loop doesn't ignore pending items during a flush
    
    Some animations may involve multiple stages of RAF requests before they
    are run. This issue may cause an animation never to fire since the rAF
    waiting queue may be modified during the flush stage and the code would
    only pay attention to its starting length. This fix makes the rAF
    flushing loop pay attention to the length with each iteration.

commit 8f819d2cb5c8025b25534529a6e897dc8805885b
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-23T22:38:58Z

    fix($animate): ensure that from styles are applied for class-based animations

commit abf59c285c3ff6af20dbf4236eba5204ae735abb
Author: Slaven Tomac <slaven.tomac@gmail.com>
Date:   2015-04-08T20:57:01Z

    fix(select): allow empty option to be added dynamically by ng-repeat
    
    The select directive supports provision of an "empty" element that is used
    if the value of the select is undefined.
    
    This fix ensures that this empty option can be provided dynamically after
    the initial compilation has completed.
    
    Closes #11470
    Closes #11512

commit 8914f8e3b1223091f54609fa40c333beedb6562a
Author: Igor Minar <igor@angularjs.org>
Date:   2015-04-20T21:24:02Z

    chore(travis): set 'sudo: false' and reenable travis cache
    
    For some reason our jobs are being routed to the 'build.linux' travis queue, which has the travis cache
    disabled. In order for us to get the cache reenabled we need to get our jobs into the 'builds.docker' queue.
    This can be achieved via setting 'sudo: false' in .travis.yaml
warning (3,100): Lines 1, 2 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 249f9b81cbad5c57cf978a47842744aadd85cdb4
Author: Andrew Austin <andrewaclt@gmail.com>
Date:   2015-03-17T02:14:01Z

    fix(ngAria): change accessibility keypress event to use event.which if it is provided
    
    In Firefox, keyboard events for printable characters (e.g. space) do not use event.keyCode.
    Use event.which if it is provided before falling back to event.keyCode.
    
    Closes #11340

commit 992114f7a7f5f39778753e0c49458f14b6290ffc
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-04-18T20:29:43Z

    fix(ngMessageFormat): ensure bindings are valid for Protractor
    
    Closes #11644
    Closes #11649

commit 103a39ca8dad0300bead15c358aad846510b2229
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-17T21:25:21Z

    fix($animate): make sure the JS animation lookup is an object lookup
    
    The lookup type was an array before, but it should be an empty object.
    
    Closes #11619

commit 042558a380de1fe17c20254149461123e7656693
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-14T18:39:22Z

    docs(MIGRATION): add notes for the migration from 1.3 to 1.4

commit 4d437ba9f7e48b1b2c1ef00958510cc8f1c093b1
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-15T22:13:22Z

    docs($animate): include docs for `on`, `off`, `enabled` and `cancel`

commit e04a887c9b506de18516600310fe6e529d9d2ca3
Author: John Hoffman <johnh@qualtrics.com>
Date:   2015-04-16T15:27:11Z

    fix($http): stop coercing falsy HTTP request bodies to null / empty body
    
    Closes #11552
    Closes #11593

commit 08411cf914d0e54667c828aeda5b4c75d62bd13b
Author: Melvin <melvin0008@users.noreply.github.com>
Date:   2015-04-16T09:57:32Z

    docs(ngMessages): fix remote include naming mismatch
    
    ng-messages-include was loading the wrong template.

commit 1459be170dabfca40501dcf219dfced5ba513169
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-16T18:33:59Z

    fix(ngAnimate): close parent animations only when there are classes to resolve
    
    Previously if a parent animation was cancelled then it would not resolve
    the runner when that happens. This is now fixed in this patch. Another
    fix in this patch ensures that a parent animation is only cancelled if
    the animation contains any classes to resolve. This prevents inline
    animations from being cancelled.

commit e41faaa2a155a42bcc66952497a6f33866878508
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-14T00:20:05Z

    feat($animate): provide support for animations on elements outside of $rootElement
    
    Beforehand it was impossible to issue an animation via $animate on an
    element that is outside the realm of an Angular app. Take for example a
    dropdown menu where the menu is positioned with absolute positioning...
    The element will most likely need to be placed by the `<body>` tag, but
    if the angular application is bootstrapped elsewhere then it cannot be
    animated.
    
    This fix provides support for `$animate.pin()` which allows for an
    external element to be virtually placed in the DOM structure of a host
    parent element within the DOM of an angular app.

commit 89f081e452e9a75c2d3bf86bfef8b7f9bd1f2b0e
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-13T21:35:11Z

    fix(ngAnimate): ensure ngClass-based classes are always resolved for CSS-enabled animations

commit 3333a5c380f830cba8efec5825cb6648f930f206
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-13T02:25:03Z

    fix(ngAnimate): do not abort animation if only `ng-anchor-in` is used

commit 7683166f262f06357a5bed980fe801c19cabb8b6
Author: Chirayu Krishnappa <chirayu@chirayuk.com>
Date:   2015-04-15T20:36:46Z

    chore(bower): minor refactor to DRY
    
    The REPOS list was duplicated in publish.sh and unpublish.sh but had
    different orderings of the repos.  This commit consolidates the list
    into a common include file so that they are always in sync.  We could
    improve the scripts a lot more but that's not in the current scope (this
    is all I need to scratch my current itch.)
    
    Closes #11605

commit 6dd64ab5f34fa19db8f90e6eabc810843089ba14
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-14T00:53:18Z

    fix(ngAnimate): ensure that a filtered-out leave animation always runs its DOM operation
    
    This patch fixes the issue where filtered-out leave animations were not
    properly run the DOM operation when closed.
    
    Closes #11555

commit 3af93a5ca83a1e7b93d240c08013202f5f55479c
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-14T03:21:59Z

    test(ngAnimate): add basic integration tests for JS/CSS $animate-based animations

commit bee14ed1e7b77ea7dc62326611380da36dec297e
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-14T05:19:53Z

    fix(ngAnimate): ensure that animations work when the app is bootstrapped on the document node
    
    Closes #11574

commit 1a0bcb1f85aac39051d4ec2e5c1153f5e94a97ef
Author: Chirayu Krishnappa <chirayu@chirayuk.com>
Date:   2015-04-15T20:11:28Z

    docs(i18n): expand the MessageFormat syntax documentation
    
    Closes #11576

commit 0d64f08005d235ad76208000e34517591b6192e5
Author: Chirayu Krishnappa <chirayu@chirayuk.com>
Date:   2015-04-15T01:10:13Z

    chore(ngMessageFormat): rename angular-messageFormat to angular-message-format
    
    Closes #11595
    Closes #11597

commit 40319a4ce20abb2441882fa4e3f645c7d03336ae
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-04-14T21:08:57Z

    docs(input[week]): add id to input element to fix e2e test

commit bee6cbf45a91492258ecdd855fb41975d1cca44e
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-04-14T20:54:55Z

    docs(ngController): fix e2e test
    
    The changes made in 2a156c2d7ec825ff184480de9aac4b0d7fbd5275 caused this test
    to fail. The test was trying to find an anchor with specified text but the
    anchor had changed to a button.

commit 8bf5654ee09a02adeecf34f7399b9607a349e6d8
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-10T21:17:00Z

    docs(ngAnimate): update broken callback ngView example

commit a689ce63be339aa271e4ec08828091979910d004
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-10T21:10:24Z

    docs($animateCss): remove out-dated return type details

commit fa0bbded1ea040fbfdb1a4339e4a374fe9717a82
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-10T20:32:27Z

    fix(ngAnimate): ensure SVG classes are properly removed

commit b6afe1b208d7b49cca3695b2bdd1c7b7c2ff635d
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-10T17:43:28Z

    docs(CHANGELOG): add changes for 1.4.0-rc.0

commit c8700f04fb6fb5dc21ac24de8665c0476d6db5ef
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-04-03T03:52:30Z

    feat($animate): complete refactor of internal animation code
    
    All of ngAnimate has been rewritten to make the internals of the
    animation code more flexible, reuseable and performant.
    
    BREAKING CHANGE: JavaSript and CSS animations can no longer be run in
    parallel. With earlier versions of ngAnimate, both CSS and JS animations
    would be run together when multiple animations were detected. This
    feature has now been removed, however, the same effect, with even more
    possibilities, can be achieved by injecting `$animateCss` into a
    JavaScript-defined animation and creating custom CSS-based animations
    from there. Read the ngAnimate docs for more info.
    
    BREAKING CHANGE: The function params for `$animate.enabled()` when an
    element is used are now flipped. This fix allows the function to act as
    a getter when a single element param is provided.
    
    ```js
    // < 1.4
    $animate.enabled(false, element);
    
    // 1.4+
    $animate.enabled(element, false);
    ```
    
    BREAKING CHANGE: In addition to disabling the children of the element,
    `$animate.enabled(element, false)` will now also disable animations on
    the element itself.
    
    BREAKING CHANGE: Animation-related callbacks are now fired on
    `$animate.on` instead of directly being on the element.
    
    ```js
    // < 1.4
    element.on('$animate:before', function(e, data) {
      if (data.event === 'enter') { ... }
    });
    element.off('$animate:before', fn);
    
    // 1.4+
    $animate.on(element, 'enter', function(data) {
      //...
    });
    $animate.off(element, 'enter', fn);
    ```
    
    BREAKING CHANGE: There is no need to call `$scope.$apply` or
    `$scope.$digest` inside of a animation promise callback anymore
    since the promise is resolved within a digest automatically (but a
    digest is not run unless the promise is chained).
    
    ```js
    // < 1.4
    $animate.enter(element).then(function() {
      $scope.$apply(function() {
        $scope.explode = true;
      });
    });
    
    // 1.4+
    $animate.enter(element).then(function() {
      $scope.explode = true;
    });
    ```
    
    BREAKING CHANGE: When an enter, leave or move animation is triggered then it
    will always end any pending or active parent class based animations
    (animations triggered via ngClass) in order to ensure that any CSS
    styles are resolved in time.

commit a057e0896a7fe2fdaba50b2515555b86e4f4be27
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-03-21T19:46:00Z

    fix(cookieReader): safely access $document so it can be mocked
    
    Closes #11373
    Closes #11388

commit 948120ecdbc4dd07880c0107564c50c7675b8a93
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-03-24T20:00:28Z

    fix(ngModel): allow setting model to NaN when asyncValidator is present
    
    Closes #11315
    Closes #11411

commit 7757f0a9e3dff7b1feb9994d750b5251230936c8
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-04-02T21:41:03Z

    chore(dependencies): general update (including new dgeni-packages)
    
    Closes #11095

commit 560566f396cd64925c5f7b3a4a4f78a2d080a4ec
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-04-02T21:32:22Z

    docs(toJson): improve option param documentation
    
    With an upgrade to dgeni-packages 0.10.13, this style of optional param
    is rendered more correctly.
    
    See #11095

commit d8d30ce67666bb15d36ee7b9cf903fe94cad5942
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-04-02T20:46:04Z

    style($browserSpec): fix typo

commit d996305b4470f80fbb1cbddf54b7d10ffbb6ab47
Author: David Li <jiawei.davidli@gmail.com>
Date:   2014-11-04T17:25:07Z

    perf($rootScope): remove history event handler when app is torn down
    
    Remember the popstate and hashchange handler registered with window
    when the application bootstraps, and remove it when the application
    is torn down
    
    Closes #9897
    Closes #9905

commit 79fa7ddf8dd56b0dcbc1fa3df242786e42f1c8e9
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2015-04-02T16:16:21Z

    test(browerTrigger): ensure touch events initialize correctly on touch enabled Chrome
    
    On certain browsers (e.g. on desktop Chrome with touch-events enabled),
    using the `initTouchEvent()` method (introduced in 06a9f0a) did not
    correctly initialize the event, nor did the event get dispatched on
    the target element.
    
    Using the `Event` constructor and manually attaching a `TouchList`,
    works around the issue (although not a proper fix).
    
    Fixes #11471
    Closes #11493

commit 65bed615dfc41bfcf93ad00db9e389e3b0a35559
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2015-04-02T17:46:10Z

    docs($http): fix $httpParamSerializerJQLike description

commit 6c8464ad14dd308349f632245c1a064c9aae242a
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2015-03-30T13:37:04Z

    feat($http): support custom params serializers
    
    Closes #3740
    Closes #7429
    Closes #9224
    Closes #11461

commit 731c8b5e2d01a44aa91f967f1a6acbadb8005a8b
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-13T11:41:22Z

    feat($anchorScroll): allow scrolling to a specified element
    
    Add an optional argument to `$anchorScroll()` to enable scrolling to an
    anchor element different than that related to the current value of
    `$location.hash()`. If the argument is omitted or is not a string,
    the value of `$location.hash()` will be used instead.
    
    Closes #4568
    Closes #9596

commit 06a9f0a95f0e72fa2e9879fe8a49e9bf69986a5f
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2015-03-31T13:59:19Z

    fix(ngTouch): register touches properly when jQuery is used
    
    If jQuery was used with Angular the touch logic was looking for touches
    under the original event object. However, jQuery wraps all events, keeping
    the original one under the originalEvent property and copies/normalizes some
    of event properties. Not all properties are copied, e.g. touches which caused
    them to not be recognized properly.
    
    Thanks to @mcmar & @pomerantsev for original patch ideas.
    
    Fixes #4001
    Closes #8584
    Closes #10797
    Closes #11488

commit 2cdb2016b9d89abfb5ab988b67d5f26f3bf21908
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2015-04-01T16:06:25Z

    feat(travis): run unit tests on iOS 8
    
    Refs #11471
    Closes #11479

commit 10ae33b2d88b04df76f519edc50a47fa30f83e96
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2015-04-01T12:02:57Z

    fix($parse): fix parse errors on older Android WebViews which choke with reserved keywords
    
    Closes #11455

commit c55a494433e619aad0c7ef9fddadc0b3fdf53915
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-03-31T04:21:09Z

    fix(ngAnimate): ensure that minified repaint code isn't removed
    
    Closes #9936

commit ffbeb32172971c2513edd4db9017646c750bce08
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2015-03-27T14:59:22Z

    refactor(filterFilter): introduce helper function for "DRYness"

commit b5002ab62ad6e13f4339e20106e1fdece14912a2
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2015-03-27T14:48:06Z

    fix(filterFilter): fix matching against `null`/`undefined`
    
    Included fixes:
    
    * Do not convert `null`/`undefined` to strings for substring matching in
      non-strict comparison mode. Prevents `null`/`undefined` from being
      matched against e.g. 'u'.
    * Let `null` (as a top-level filter expression) match "deeply" (as do
      booleans, numbers and strings).
      E.g. let `filterFilter(arr, null)` match an item like `{someProp: null}`.
    
    Closes #11432
    Closes #11445

commit 393f50324c29c9a2a83292085f564d4e15e54525
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2015-03-27T10:44:56Z

    style(filterFilter): fix indentation and remove newline for consistency

commit 0a9c4681c2f1d15819c8cffde2aceb5e4c818749
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-31T15:33:47Z

    style(ngStyle): remove unused $log param

commit 50bd7059e1f4fcf4b00ee5c7161cbddc46d427d7
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-31T15:09:14Z

    test(ngStyle): should cope with both `''` and `'0px'` for initial height

commit da75d138b144d196fc2b397c7a86a74528c151a5
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-03-23T20:35:50Z

    test(ngStyle): ensure lazy one-time binding is supported
    
    Closes #11405

commit 171b9f7f2339ef9047b8526b2c3f36bb58d14feb
Author: Brent Dearth <brent@pedago.com>
Date:   2015-03-27T17:55:48Z

    perf(ngOptions): only perform deep equality check on ngModel if using track by
    
    Closes #11448
    Closes #11447

commit 73f3515ba79aace9332e140ff60615a425c5f4c4
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2015-03-27T10:24:48Z

    refactor($compile): remove unused `return` statement
    
    As discussed in
    https://github.com/angular/angular.js/commit/89447b3f2b4c6db62c24473a81fedc3b04242b85#commitcomment-10280666.
warning (4,100): Lines 2 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 7e5c447fa9ad7d81cc818d6e79392c3e4a6b23a0
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-03-23T22:07:04Z

    fix(select): don't call $render twice if $viewValue ref changes
    
    Credits to @tepez for the fix
    
    Closes #11329
    Closes #11412

commit b2b33608a3d25959f4843b2f47a1f9431f60f563
Author: Fred Sauer <fredsa@google.com>
Date:   2015-03-24T21:48:39Z

    docs($route): add param info for `$routeUpdate` event
    
    Closes #11419

commit 448e789142e1abf9dcd5344cc009f695ff965e38
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-25T14:02:49Z

    docs(misc/FAQ): fix typo

commit b8dbdb0c5e2cd176c6d94d60f781cfc02e646592
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2015-02-14T05:15:40Z

    perf(benchmark): add ngmodel benchmarks to largetable-bp
    
    Closes #11082

commit 67af519764f1b10e9adba2ce0e99678aabc21910
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-23T12:09:39Z

    docs(FAQ): add info about Anglar 1's versioning strategy
    
    See https://github.com/angular/angular.js/issues/10122#issuecomment-84139724

commit 4f12ed0e4ea2acbcd8ea85ee59aa8ed12c13337f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-23T11:58:01Z

    docs(filters): clarify filter name restrictions
    
    See #10122

commit afd0807520133e1dc97222c714d3cab2992649f1
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-03-22T12:53:51Z

    docs($compile): clarify link fn's controller argument
    
    Also add "bindToController" to exampe directive definition object.
    
    Closes #10815

commit 6a6f403f24e91a1c4a053ee1da746fa29d92a956
Author: Bradley Price <bradleyprice@gmail.com>
Date:   2015-03-22T09:47:08Z

    docs($http): remove trailing comma
    
    Remove trailing comma to keep the same flow with all other code examples on page.

commit 7811eadac7e0be7a4a1c8e08f464de639ba44503
Author: wiseleo <github@crashproofsolutions.com>
Date:   2015-03-22T06:36:39Z

    docs(orderBy): replace operator = with ===
    
    Fix documentation error on line 20 incorrectly mentioning
    an assignment operator in a comparison operation.
    Code on line 235 uses strict comparison operator.
    
    Closes #11392
    Closes #11393

commit e5d1d6587d1f38898bca673a829a0bc0ffaaf2c8
Author: Yuvraj Patil <yuvi314@users.noreply.github.com>
Date:   2015-03-20T06:57:57Z

    docs(guide/Unit Testing): update Jasmine's description
    
    Jasmine is a "behavior-driven development framework",
    not a "test-driven development framework"
    
    Closes #11383

commit 8c52f1daf4d07e1c6caecef03a7cdcbaa7be3342
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-03-21T13:14:28Z

    docs(guide/scope): fix grammar
    
    Closes #9829

commit ee6a3ccd2420858b49aacbb6b33236bb900b1d4d
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-03-21T13:09:31Z

    docs(guide/direcive): don't use shorthand in ddo
    
    All the other examples use the full syntax.
    Closes #11180

commit e0e40e8c0a6c730cceed91b4c0737b64714a7d2e
Author: RaphStein <raphaelsteinmann@gmail.com>
Date:   2015-03-09T17:06:08Z

    docs(ngAria): change aria-live attribute value from polite to assertive
    
    For ngMessages directive ngAria generates aria-live with value assertive and not polite.
    
    Closes #11280

commit f8c8cf698aa23640249d79fd405605694478e4f7
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2015-01-28T15:14:42Z

    fix($rootScope): allow destroying a root scope
    
    When running (i.e. bootstrapping and killing) multiple apps on the same page,
    it makes sense to destroy the root scope.
    
    Closes #11241
    Closes #10895

commit 9f7a80c53d42c438997137087ed72f9e6a0f8885
Author: Wesley Cho <wesley.cho@gmail.com>
Date:   2015-03-20T04:17:33Z

    docs($httpBackend): change to more friendly language
    
    - Change s**t to more neutral word
    
    Closes #11380
    Closes #11364

commit bea99e34a48a0becb5908e0e2aaa72e6975a7472
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-03-19T21:40:00Z

    chore(ci): fix location of print logs from wait_for_browser_provider

commit c7ebce6fb8eae878caab4810067f5adef0d1f908
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-03-18T23:23:30Z

    chore(test): bump Protractor version to 2.0.0

commit 41428477ed15d73fc7e93bd80e6eafe6b8fc6aec
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-19T14:27:35Z

    docs(input[number]): clarify that model must be of type number
    
    The docs also now link through to the error doc, which contains a runnable
    example of how to work around this restriction.
    
    Closes #11157
    Closes #11334

commit cc4213f03e0e2833b1331800ecaa05bbf871cdc2
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-19T14:26:24Z

    chore(docs): improve error doc layout and linking
    
    You can now link to an error by its name, namespace:name or error:namespace:name.
    For example these would all link to https://docs.angularjs.org/error/$compile/ctreq
    
    ```
    {@link ctreq}
    {@link $compile:ctreq}
    {@link error:$compile:ctreq}
    ```

commit 7c9ad277ade4a01ed256f6e06d62eb3406f5c968
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-19T14:24:23Z

    docs(error/ngModel/numfmt): provide documentation for this error
    
    See: https://github.com/angular/angular.js/commit/db044c408a7f8082758b96ab739348810c36e15a#commitcomment-7577199
    
    Closes #11157
    Closes #11334
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit ea9fd82ce1c7dc50b3f589da1dac2276663882f9
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-03-17T22:38:11Z

    chore(ci): force travis to print logs after driver provider timeout
    
    Travis does not do the after_script step if before_script fails,
    so wait_for_browser_provider.sh was not printing out logs.
    Force it to print them manually.

commit 44337f63fa94116795e83e3a764a6ba6782809c7
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-03-13T17:30:39Z

    fix(ngAria): handle elements with role="checkbox/menuitemcheckbox"
    
    Fixes #11317
    Closes #11321

commit 4b7a46adadeecd0090b97c6371a5950a9fabcd2c
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-03-17T16:58:21Z

    chore(ci): make wait_for_browser_provider time out after 2 minutes
    
    Before, if something went wrong, wait_for_browser_provider.sh would
    wait indefinitely, and logs would never get printed. Now, we'll bail
    early, and get some actual logs on what the problem was.
    
    Closes #11350

commit 1af563d43e74cb7be53e815b66fd91dd93986ed6
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-16T12:36:53Z

    fix($http): throw error if `success` and `error` methods do not receive a function
    
    Closes #11330
    Closes #11333

commit 1e58488ad65abf7031bab5813523bb9d86dbd28c
Author: Chirayu Krishnappa <chirayu@chirayuk.com>
Date:   2015-02-12T21:45:25Z

    feat($interpolate): extend interpolation with MessageFormat like syntax
    
    For more detailed information refer to this document:
    https://docs.google.com/a/google.com/document/d/1pbtW2yvtmFBikfRrJd8VAsabiFkKezmYZ_PbgdjQOVU/edit
    
    **Example:**
    
    ```html
    
    {{recipients.length, plural, offset:1
        =0 {You gave no gifts}
        =1 { {{ recipients[0].gender, select,
                  male {You gave him a gift.}
                  female {You gave her a gift.}
                  other {You gave them a gift.}
              }}
           }
        one { {{ recipients[0].gender, select,
                  male {You gave him and one other person a gift.}
                  female {You gave her and one other person a gift.}
                  other {You gave them and one other person a gift.}
              }}
           }
        other {You gave {{recipients[0].gender}} and # other people gifts. }
    }}
    ```
    
    This is a SEPARATE module so you MUST include `angular-messageformat.js`
    or `angular-messageformat.min.js`.
    
    In addition, your application module should depend on the "ngMessageFormat"
    (e.g. angular.module('myApp', ['ngMessageFormat']);)
    
    When you use the `ngMessageFormat`, the $interpolate gets overridden with
    a new service that adds the new MessageFormat behavior.
    
    **Syntax differences from MessageFormat:**
    
    - MessageFormat directives are always inside `{{ }}` instead of
      single `{ }`.  This ensures a consistent interpolation syntax (else you
      could interpolate in more than one way and have to pick one based on
      the features availability for that syntax.)
    - The first part of such a syntax can be an arbitrary Angular
      expression instead of a single identifier.
    - You can nest them as deep as you want.  As mentioned earlier, you
      would use `{{ }}` to start the nested interpolation that may optionally
      include select/plural extensions.
    - Only `select` and `plural` keywords are currently recognized.
    - Quoting support is coming in a future commit.
    - Positional arguments/placeholders are not supported. They don't make
      sense in Angular templates anyway (they are only helpful when using
      API calls from a programming language.)
    - Redefining of the startSymbol (`{{`) and endSymbol (`}}`) used for
      interpolation is not yet supported.
    
    Closes #11152

commit 170ff9a37dea8772dda7c89e84176ac1a8992878
Author: Wesley Cho <wesley.cho@gmail.com>
Date:   2015-03-09T18:12:25Z

    fix($compile): throw error on invalid directive name
    
    Directive names must start with a lower case letter.
    Previously the compiler would quietly fail.
    This change adds an assertion that fails if this is not the case.
    
    Closes #11281
    Closes #11109

commit e57138d7eff1210f99238c475fff57530bf0ab19
Author: rodneyebanks <rodney@rodneyebanks.com>
Date:   2015-03-13T05:01:48Z

    feat(angular.Module): add `decorator` method
    
    Closes #11305
    Closes #11300

commit 9093efe062a9d60a35136e444e2130daa6161988
Author: jasperSpeicher <holler@jasperspeicher.com>
Date:   2015-03-12T22:12:22Z

    docs(ngRepeat): improve the explanation of keys
    
    Closes #11310

commit 8028315640bac6eae17297270d4ee1892abf6add
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2015-03-17T12:17:28Z

    test($compile): make test cases more specific for #11326

commit 9900610eea4ece87b063f2aa9d82c75c369927df
Author: James Talmage <james@talmage.io>
Date:   2015-03-14T02:20:35Z

    fix($compile): update data() when controller returns custom value
    
    When controller functions return an explicit value that value should
    be what is passed to the linking functions, and to any child/sibling
    controllers that `require` it. It should also be bound to the data
    store on the dom element.
    
    Closes #11147
    Closes #11326

commit db866f1f867752f5be082c348f7fcefffcfbd305
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-17T12:06:22Z

    docs(CHANGELOG): add changes for 1.4.0-beta.6 and 1.3.15

commit d8492f43319f95c4b03123142697f5d6e1b2e358
Author: svershin <svershin@gmail.com>
Date:   2015-03-14T10:12:23Z

    docs(misc/Downloading): update o latest stable version
    
    Updated the CDN link and description to 1.3.14
    
    Closes #11327

commit 67688d5ca00f6de4c7fe6084e2fa762a00d25610
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2015-03-10T21:27:10Z

    fix($sanitize): disallow unsafe svg animation tags
    
    After #11124 got merged, a security vulnerability got introduced.
    Animation in SVG became tolerated by the sanitizer.
    
    Exploit Example:
    ```
    <svg>
      <a xmlns:xlink="http://www.w3.org/1999/xlink" xlink:href="?">
        <circle r="400"></circle>
        <animate attributeName="xlink:href" begin="0" from="javascript:alert(1)" to="&" />
      </a>
    </svg>
    ```
    
    Here we are animating an anchor's href, starting from a value that's a javascript URI,
    allowing the executing of arbitrary javascript in the process.
    
    Preventing only the animation of links is tricky, as SVG is weird and namespaces aren't predictable.
    We've decided to have the sanitizer filter out svg animation tags instead.
    
    Considering the sanitizer is commonly used to sanitize untrusted HTML code, this shouldn't affect
    many apps in the wild. Also, no release has been with #11124 in it, but not this fix.
    
    Closes #11290

commit 9e8a687c370297688d59bcfa430d2142255302b6
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2015-03-10T20:26:27Z

    chore(security): add warning banner to top of security sensitive files

commit e6688ec280e5e4ab1fcc6a2f7bf36b72dc9ae225
Author: Amy <meldaravaniel@users.noreply.github.com>
Date:   2015-03-13T15:05:38Z

    docs(guide/Forms): format headers to match other docs
    
    Primary header with page title, secondary headers for each description section.

commit 4fdac4d22fc8eed23cf0a3f5a6a97d758cb10615
Author: Amy <meldaravaniel@users.noreply.github.com>
Date:   2015-03-13T15:01:26Z

    docs(guide/Data Binding): add heading to page
    
    the other pages have one, this makes them look more unified.

commit 2f4be3e2b9ec8f2fd2fc71aac83ef343521de3dd
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-03-03T07:14:30Z

    chore(apis): add HashMap to the DI
    
    HashMap will be used inside of angular-animate.js to store details of
    ongoing animations on a per-element basis. Right now HashMap is only
    available in core, but this patch will make it available to other areas.
    
    Closes #11311

commit 3086fcd644eb9c91db71f516ae051325cab195f5
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-03-11T20:33:43Z

    chore(ci): bump sc version to 4.3.7

commit 210c18418469e9e74a16f1627a265d4f3d6b47cc
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-28T13:36:20Z

    style(ngOptionsSpec): ensure two newlines between specs

commit 1c3bbada27f2f628a431e1ce9e8f5024a29eba20
Author: Ciro Nunes <ciroanunes@gmail.com>
Date:   2015-03-11T12:02:46Z

    docs($templateCache): highlight the $templateCache service
    
    Closes #11294

commit 67297de109503f684479324a6699ead0e1e51f3b
Author: Marcin Wosinek <marcin.wosinek@gmail.com>
Date:   2015-03-12T14:13:19Z

    docs(ngMessage): move up ngMessages link

commit 68146cc09205c3f6eec91626edcd5724abb34b56
Author: Amy <meldaravaniel@users.noreply.github.com>
Date:   2015-03-12T15:32:00Z

    docs(guide/Conceptual Overview): add a hyphen for clarity
    
    Minor change, but the heading for "View independent business logic..."
    would be more clear if it had a hyphen, "View-independent".
    Perhaps it's because I'm new to javascript and its terminology,
    but I read "View" as a verb rather than a noun on the first pass and
    had to read on a bit to understand that it was, instead,
    referring to The View. If you go just by grammar rules,
    making "view independent" into the compound adjective,
    "view-independent", makes it clear that it is modifying "business logic".
    (http://www.grammarbook.com/punctuation/hyphens.asp - see Rule 1).

commit c01b1f47c0c4651305bd5a7e7536df7d090003e7
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-12T19:58:38Z

    test(ngMock): test shallow copy of mock controller bindings
    
    See #11239

commit 1fc87e2b6adf2ce6d17bdc93956b8c998c6817cd
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-03-11T17:53:45Z

    chore(ci): turn off verbose logging for sauce connect
    
    We have not used the verbose data from these logs for months,
    and it makes the Travis UI very slow.

commit 9b2a4c6851b783bdf15507201c213ac5dc91cae1
Author: Rouven Weßling <me@rouvenwessling.de>
Date:   2015-03-05T00:40:08Z

    test(IE8): remove workarounds for IE8

commit 2b4dfa9e2b63d7ebb78f3b0fd3439d18f932e1cd
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-11T11:58:01Z

    fix(date filter): display localised era for `G` format codes
    
    This implementation is limited to displaying only AD (CE) years correctly,
    since we do not support the `u` style year format that can be used to represent
    dates before 1 AD.
    
    Closes #10503
    Closes #11266

commit 68dbbfbf3289a0e16683031a47112c401443e656
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-06T14:54:54Z

    chore(ngLocale): regenerate locale files to include ERA info

commit 4acb0af24c7fb3705a197ca96adc532de4766a7a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-06T14:54:54Z

    fix(ng/$locale): add ERA info in generic locale
    
    This change also updates the closure i18n converter to pull in the ERA
    info for generated locale files.

commit bb5bf7f8162d11610a53428e630b47030bdc38e5
Author: robiferentz <robiferentz@gmail.com>
Date:   2015-03-09T07:11:42Z

    fix(jqLite): attr should ignore comment, text and attribute nodes
    
    Follow jQuery handling of the `attr` function
    
    Close #11038

commit 1924cf221695f4abcf2e73e26b93c113571118ac
Author: Dave Jeffery <dave@davejeffery.com>
Date:   2015-03-10T10:11:13Z

    docs(angular.extend): remove reference to non-existent parameter
    
    The `deep` property is hard-coded to `false` and is not configurable
    as the docs suggest.
    
    Closes #11284

commit fb7db4a07bd1b0b67824d3808fe315419b272689
Author: Rouven Weßling <me@rouvenwessling.de>
Date:   2015-03-04T23:28:07Z

    fix(rootScope): prevent memory leak when destroying scopes
    
    Closes #11173
    Closes #11169

commit 4f1f9cfdb721cf308ca1162b2227836dc1d28388
Author: gdi2290 <github@gdi2290.com>
Date:   2015-01-22T18:46:00Z

    feat($interval): pass additional arguments to the callback
    
    Similar to how [`setInterval`](http://mdn.io/setInterval#Syntax) works, this
    commit allows users of `$interval` to add additional parameters to the call,
    which will now be passed on to the callback function.
    
    Closes #10632

commit 3a4b6b83efdb8051e5c4803c0892c19ceb2cba50
Author: gdi2290 <github@gdi2290.com>
Date:   2015-01-22T18:48:14Z

    feat($timeout): pass additional arguments to the callback
    
    Similar to how [`setTimeout`](mdn.io/setTimeout#Syntax) works, this commit
    allows users of `$timeout` to add additional parameters to the call, which
    will now be passed on to the callback function.
    
    Closes #10631

commit 41fdb3d5367a7e439822ebd7fc4a473b3a89feaa
Author: bborowin <bborowin@gmail.com>
Date:   2015-02-27T16:01:03Z

    docs($compile): clarify when require will throw
    
    To make things less confusing, explicitly state that require
    WILL NOT throw a compile error if a link function is not specified.
    
    Closes #11206
    stackoverflow.com/questions/28730346/require-ddo-option-of-angular-directive-does-not-throw-an-error-when-it-should
warning (7,100): Lines 5 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit f227f7a5af0934e7c4c93ac6f41b95c42d729a34
Author: jmarkevicius <joe.markevicius@ostmodern.co.uk>
Date:   2015-03-03T11:05:42Z

    docs(guide/Animations): change *then* to *than*

commit 248b036888fa104cb74a0e5eca5591ef40c4c54e
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-03-08T12:21:32Z

    docs(tutorial/0 - Bootstrapping): clarify where the callback is registered
    
    Closes #11270

commit 3fd48742b0fecbc470c44b465ba90786bda87451
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-03-06T13:48:33Z

    test(ngJq): add e2e tests
    
    Closes #11182

commit 17f02d5bb2f1a577cf41d9abef017c61a6eca6be
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-03-05T18:32:16Z

    chore(tests): don't rewrite urls for external scripts

commit 342e5f3ce38d2fd10c5d5a98ca66f864286a7922
Author: Michel Boudreau <michelb@pageuppeople.com>
Date:   2015-02-12T01:18:42Z

    fix(ngJq): don't rely on jqlite
    
    Closes #11044

commit 44e9d2ca6ce97220d306139dd8cb54eba2af71af
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-06T11:54:55Z

    docs(isNumber): fix link to isFinite

commit 7705edc0da2138734e3792572f6f25d1ef3876a9
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-06T11:26:20Z

    docs(isNumber): add info about using `isFinite` to exclude `NaN`
    
    Closes #11230

commit d02d0585a086ecd2e1de628218b5a6d85c8fc7bd
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2015-03-04T17:14:40Z

    feat(ngMock): allow mock $controller service to set up controller bindings
    
    Adds a new mock for the $controller service, in order to simplify testing using the
    bindToController feature.
    
    ```js
    var dictionaryOfControllerBindings = {
      data: [
        { id: 0, phone: '...', name: '...' },
        { id: 1, phone: '...', name: '...' },
      ]
    };
    
    // When the MyCtrl constructor is called, `this.data ~= dictionaryOfControllerBindings.data`
    $controller(MyCtrl, myLocals, dictionaryOfControllerBindings);
    ```
    
    Closes #9425
    Closes #11239

commit 2d0eda10e43f6b079b531c507282fad082ea0762
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-04T21:25:01Z

    docs(ngMessageExp): split ngMessage docs up to show its alias more clearly

commit caa0b9dab3945ed824543781b1ffb65d763581c9
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-04T13:13:34Z

    chore(privateMocks): use global `angular` to access helpers in `they`
    
    When using `they` in modules such as `ngMessages` we do not have access to
    the internal helper functions.

commit 0c541cfb2ae20721b6ed231e2c1a7ca17accd2d6
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-03-04T12:21:29Z

    chore(privateMocks): replace multiple occurrences of $prop for they()

commit 2404b77e481bf60e0c836107ca4e07aa8e2ad6d3
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-04T12:20:49Z

    chore(gruntFile): add tthey and xthey to ddescribe-iit check

commit 87834537840b74744de8e136b027e4456080bb43
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-04T12:07:51Z

    style(privateMocks): remove unnecessary comment

commit e650c45894abe6314a806e6b3e32c908df5c00fd
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-01-25T23:17:12Z

    feat(ngMock): add `they` helpers for testing multiple specs
    
    There are now three new test helpers: `they`, `tthey` and `xthey`, which
    will create multiple `it`, `iit` and `xit` blocks, respectively, parameterized
    by each item in a collection that is passed.
    
    (with tests and ammendments by @petebacondarwin)
    
    Closes #10864

commit 82000111dc79e525aafa11debf2e241adba6add0
Author: Steve Mao <maochenyan@gmail.com>
Date:   2015-03-01T07:14:40Z

    docs(CONTRIBUTING): add whitespaces for consistent styling
    
    Closes #11214

commit ddc612056e4203eb7466f84e4fb0cce610eadb15
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-02-07T17:35:31Z

    refactor(filters/ngModel): extract common methods
    
    Closes #11005

commit 0413bee8cc563a6555f8d42d5f183f6fbefc7350
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-02-07T15:18:18Z

    feat(ngModel): support conversion to timezone other than UTC
    
    Closes #11005

commit c0498d45feb913c318224ea70b5adf7112df6bac
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-18T21:50:18Z

    feat(angular.merge): provide an alternative to `angular.extend` that merges 'deeply'
    
    Closes #10507
    Closes #10519

commit f5917763130e2dedeb02ee4a09bc19323d1c1675
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-03T14:13:13Z

    test(filterFilter): improve tests related to custom `toString`

commit f8c421617096a8d613f4eb6d0f5b098ee149c029
Author: Martin R. Hufsky <martin@figuro-theater.de>
Date:   2014-12-22T08:53:48Z

    feat(filterFilter): compare object with custom `toString()` to primitive
    
    Closes #10464
    Closes #10548

commit 9b35dfb658411ff12ded73be44e52072e43e0c1c
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-03-02T20:16:52Z

    refactor($browser): remove private polling mechanism
    
    The only feature of Angular using this mechanism was `$cookies`,
    which no longer mirrors the browser cookie values and so does not
    need to poll.
    
    Closes #11222

commit 53c663699126815eabc2a3bc1e3bafc8b3874268
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-03-02T20:08:04Z

    feat($cookiesProvider): provide path, domain, expires and secure options
    
    This change provides properties on `$cookiesProvider` so that you can set the application
    level default options for cookies that are set using the `$cookies` service

commit 92c366d205da36ec26502aded23db71a6473dad7
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-03-02T19:46:51Z

    feat($cookies): allow passing cookie options
    
    The `put`, `putObject` and `remove` methods now take an options parameter
    where you can provide additional options for the cookie value, such as `expires`,
    `path`, `domain` and `secure`.
    
    Closes #8324
    Closes #3988
    Closes #1786
    Closes #950

commit 38fbe3ee8370fc449b82d80df07b5c2ed2cd5fbe
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-03-02T18:52:58Z

    feat($cookies): move logic into $cookies and deprecate $cookieStore
    
    The new API on `$cookies` includes:
    
     * `get`
     * `put`
     * `getObject`
     * `putObject`
     * `getAll`
     * `remove`
    
    The new API no longer polls the browser for changes to the cookies and no longer copy
    cookie values onto the `$cookies` object.
    
    The polling is expensive and caused issues with the `$cookies` properties not
    synchronizing correctly with the actual browser cookie values.
    
    The reason the polling was originally added was to allow communication between
    different tabs, but there are better ways to do this today (for example `localStorage`).
    
    DEPRECATION NOTICE:
    
    `$cookieStore` is now deprecated as all the useful logic
    has been moved to `$cookies`, to which `$cookieStore` now simply
    delegates calls.
    
    BREAKING CHANGE:
    
    `$cookies` no longer exposes properties that represent the current browser cookie
    values. Now you must explicitly the methods described above to access the cookie
    values. This also means that you can no longer watch the `$cookies` properties for
    changes to the browser's cookies.
    
    This feature is generally only needed if a 3rd party library was programmatically
    changing the cookies at runtime. If you rely on this then you must either write code that
    can react to the 3rd party library making the changes to cookies or implement your own polling
    mechanism.
    
    Closes #6411
    Closes #7631

commit 997fdea1ee125b6ac1bc6b3ae319e83657c5eab9
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-03-02T11:42:21Z

    refactor(ngCookies): split $cookies/$cookieStore to two files

commit 76b1b2bec26d04730ef3c1d780abb359c3eb7de4
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-03-02T11:24:30Z

    refactor($browser): split cookie access into $$cookieReader and $$cookieWriter services

commit bb365070a3ed7c2d26056d378ab6a8ef493b23cc
Author: Marcy Sutton <marcy@substantial.com>
Date:   2015-03-02T10:39:49Z

    feat(ngAria): add `button` role to `ngClick`
    
    Closes #9254
    Closes #10318

commit 0f50b01cc721ec682f0ded16eff0d73d3bceaa11
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-03-02T10:39:28Z

    test(aria): clean up test style and rename helper
    
    Also removes unnecessary calls to `$apply`

commit 29cdaee2b6e853bc3f8882a00661698d146ecd18
Author: Marcy Sutton <marcy@substantial.com>
Date:   2014-12-04T00:08:53Z

    feat(ngAria): add roles to custom inputs
    
    This change adds the missing roles: `slider`, `radio`, `checkbox`
    
    Closes #10012
    Closes #10318

commit 410f7c682633c681be641cd2a321f9e51671d474
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2015-02-18T06:37:50Z

    fix(form): allow dynamic form names which initially evaluate to blank

commit 9d071b2fc0471a0e9e72c8954b667ab8281e68bf
Author: Josh Kramer <josh@joshkra.me>
Date:   2015-02-24T19:32:37Z

    docs(ngModel): fix contenteditable description
    
    contenteditable is supported in many more browsers than Angular itself is.
    
    http://caniuse.com/#feat=contenteditable
    
    Closes #11172

commit 7cfa79e98e54a7738722c0453432b70fbde1b6e7
Author: Marcin Wosinek <marcin.wosinek@gmail.com>
Date:   2015-02-10T11:27:45Z

    refactor(interpolate): remove redundant $watchGroup param
    
    Closes #11021

commit 80f139b8607ce8ef066f0a23142cfb0aebbdc0c2
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-27T21:53:09Z

    chore(ngLocale): update locales with FIRSTDAYOFWEEK and WEEKENDRANGE

commit 2c4ffd6af4eb012c4054fe7c096267bbc5510af0
Author: Dav <davidj.utbm@gmail.com>
Date:   2015-02-25T12:08:06Z

    fix(filterFilter): do not throw an error if property is null when comparing objects
    
    Closes #10991
    Closes #10992
    Closes #11116

commit d7ec5f392e1550658ddf271a30627b1749eccb69
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-02-27T00:46:49Z

    fix(ngMessages): ensure that multi-level transclusion works with ngMessagesInclude
    
    ngRepeat and any other directives that alter the DOM structure using
    transclusion may cause ngMessagesInclude to behave in an unpredictable
    manner. This fix ensures that the element containing the ngMessagesInclude
    directive will stay in the DOM to avoid these issues.
    
    Closes #11196

commit bfd7b227dbf826dcda351916881821ebceddc797
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-25T11:01:29Z

    chore(code.angularjs.org/publish): push snapshot from jenkins master build
    
    Since the CI server is not available, we are not able to pull the current
    build from it to update the snapshot.
    
    This commit changes Jenkins to push the snapshot directly
    to the code.angularjs.org repository on every successful master build.

commit 581ee9d0b6aacd76d9ede56ab6c735b2691f9193
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-02-24T17:22:39Z

    chore(ci): update Karma to 0.12.32-beta.0
    
    This will hopefully make the CI more stable because of its updated
    version of socket.io.

commit 57aa00e5dce758cfd32121728dcb82f091aa694e
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-24T17:50:11Z

    docs(CHANGELOG): add changes for 1.4.0-beta.5 and 1.3.14

commit 958bc1ab77860220f51c62006cbc817904291222
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-24T14:58:43Z

    chore(bower/publish): run local precommit script if available
    
    Closes #11164

commit 3bc429ad9f347139d09dceae6aeaaf7f16e08ddd
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-02-23T19:49:37Z

    chore(grunt): use path.normalize in grunt shell:npm-install
    
    This makes the command runnable on Windows clients.

commit d8832d552732684894853c7f364af0440f7e5abe
Author: Tero Parviainen <tero@teropa.info>
Date:   2014-10-21T09:26:25Z

    docs(ngRepeat): extend description of tracking and duplicates
    
    Add a section to the documentation on how tracking between items and DOM
    elements is done, and why duplicates are not allowed in the collection.
    
    Describe how the default tracking behaviour can be substituted with track by.
    
    Tweak the wording in the `track by` section to discuss “tracking expressions”
    instead of “tracking functions”.
    
    Closes #8153

commit f6d0ac5bc83daf03fdcd2d8b2ea59b7c6c66414e
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-02-22T18:17:16Z

    docs(ngDisabled): clarify the explanation of attributes & interpolation
    
    Closes #11032
    Closes #11133

commit 0356d72cd9006b53fa626b41a058ca1c19fb5bad
Author: Igor Minar <igor@angularjs.org>
Date:   2015-02-22T01:40:33Z

    chore(travis,grunt): extract the npm install and cache busting logic into install-dependencies.sh
    
    So now we are DRY.
    
    Added extra error checking and improved the grunt file init setup so that stdio is visible in console.
    
    Closes #11110
warning (5,100): Lines 3 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit a773f89bc96a1aae1f0fecaa4e66476c8f982f20
Author: Igor Minar <igor@angularjs.org>
Date:   2015-02-21T20:08:45Z

    chore(grunt): blow away cached node_modules when npm-shrinkwrap.json changes
    
    this replicates the travis setup in grunt from the previous commit
    
    the reason why we duplicate this rather than having just a single place for this code is so that
    we can individually time the actions on travis

commit f497358df1ece0dfd1a93aca10ae8cfac182cb78
Author: Igor Minar <igor@angularjs.org>
Date:   2015-02-21T05:52:08Z

    chore(travis): don't break the build when travis cache is empty
    
    `du` returns error code 2 when any of the directories don't exist which breaks the build.
    
    this scenario is common when the cache was emptied or when travis is building forks that don't have travis cache enabled
warning (5,100): Lines 3 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 500d352901613a342f89b4afcbdf65d705f5eb8d
Author: Igor Minar <igor@angularjs.org>
Date:   2015-02-21T04:20:27Z

    chore(travis): blow away cached node_modules when npm-shrinkwrap.json changes
    
    `npm install` blindly accepts the node_modules cache and doesn't verify if it matches requirements in the current npm-shrinkwrap.json.
    
    This means that if we are using travis cache and npm-shrinkwrap.json changes npm will keep on using the old dependencies, in spite of the guarantees that shrinkwrap claims to offer.
    
    https://github.com/angular/angular.js/pull/11110#issuecomment-75302946
    
    With this change, we will blow away the node_modules directory if the shrinkwrap changes compared to the one
    used to populate node_modules.
warning (3,100): Lines 1, 3, 7 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 05ae2815dcd223dbb27bc774132906466e0ed763
Author: Igor Minar <igor@angularjs.org>
Date:   2015-02-20T18:37:35Z

    chore(karma): use karma 0.12.31 instead of a custom fork
    
    Previously Vojta set us up to use a custom fork of Karma that used socket.io 1.3.4. This change moves us to an official release of Karma but downgrades socket.io back to 0.9.16.
    
    We now need to hurry up and finish the socket.io upgrade in karma which was blocked on shrinkwrap issues in Angular that are resolved with the previous few commits in this PR.
warning (3,100): Lines 1, 3 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit f88178323ad8a21005f727ce642fc4b00d1bda34
Author: Igor Minar <igor@angularjs.org>
Date:   2015-02-20T17:50:38Z

    chore(clean-shrinkwrap): drop `from` property from the clean shrinkwrap
    
    it usually contains urls to temp directories which are not interesting, the info
    we do want to preserve is in the `resolved` property and we do keep that one.

commit 76edec7f9b6dd35c9887d778c0f06085ba0f8c36
Author: Igor Minar <igor@angularjs.org>
Date:   2015-02-20T17:50:38Z

    chore(clean-shrinkwrap): preserve git+https:// resolved property
    
    previously we thought that git:// was enough, but we also want git+https:// otherwise we can miss important info
    in clean shrinkwrap file
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 367c7d90d4d999e3b9f46890c321cac5d07bd748
Author: Igor Minar <igor@angularjs.org>
Date:   2015-02-20T05:34:46Z

    chore(npm): update npm dependencies

commit 750d06bc25c0cabc8ab39a6dcd63e79074b34fe9
Author: Igor Minar <igor@angularjs.org>
Date:   2015-02-20T06:30:25Z

    chore(npm/travis): upgrade to npm 2.5 and require it via package.json
    
    currently karma's dependencies don't install on node 0.12 or io.js so we'll just update npm in hope that that
    this will mitigate "cb() never called!" erorrs. See: https://travis-ci.org/angular/angular.js/jobs/51474043#L2181
warning (3,100): Lines 1, 2 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit efb74642a19cd73538e2ae90d5b9777e8c924b5d
Author: Igor Minar <igor@angularjs.org>
Date:   2015-02-20T05:17:39Z

    chore(npm): don't clean npm-shrinkwrap.json instead generate npm-shrinkwrap.clean.json
    
    Previously we would clean up npm-shrinkwarp.json file in order to achieve serialization
    stability, which would then allow us to create human readable diffs that allow code reviews
    of npm-shrinkwrap to be meaningful.
    
    This cleanup process does have an impact on the functionality of npm which was only recently
    discovered by Vojta, when we tried to update to new Karma version. See: Automattic/engine.io-client#370
    
    According to Julie, the root cause of these issues is npm/npm/#3581.
    
    The workaround implemented in this commit is not to interfere with npm-shrinkwrap.json file, but instead
    preserve the cleaned up version of its content in npm-shrinkwrap.clean.json which can then be used to
    produce human readable diffs for code reviews of npm dependency updates.
warning (8,100): Lines 6, 10, 11 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit ec27ce71984e04a5cd9fd78b640a0f1cf538b8f1
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2015-02-14T05:31:56Z

    test($interpolate): ensure constant interpolation watchers are removed
    
    Closes #11057

commit cbedff06190a14183c29a666d96bb80e8803b951
Author: awdyson <awdyson@gmail.com>
Date:   2015-02-19T23:28:21Z

    docs($sce): fix typo
    
    Closes #11108

commit 5cdefba1b41a75cf256624ac844b676757c2bf28
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2015-02-18T05:47:34Z

    docs(limitToFilter): mark the `begin` param as optional
    
    Closes #11094

commit b299e7313008161b395dc1c710d4e2bf124e5b62
Author: bhalajin <bhalaji@solitontech.com>
Date:   2015-02-17T04:59:52Z

    docs(guide/Services): fix unit test example
    
    Closes #11081

commit 16f12c86f62749762a6f758be744be83ab64d76e
Author: Yousef <askyous@gmail.com>
Date:   2015-02-11T16:20:13Z

    docs(tutorial/12): fix grammar and punctuation
    
    Closes #11036
    Closes #11037

commit a9e02de5e28c6789c6539358e90610ee8027e0da
Author: Ahmed Aderopo Alejo <adebunky@gmail.com>
Date:   2015-02-11T02:09:16Z

    docs(minerr/unpr): provide more info on $scope injection errors
    
    Closes #11030

commit 0a8e113542080b65b9e12c2f2989adf0f56d8954
Author: Haowei Zhang <harveyzhang@users.noreply.github.com>
Date:   2015-02-10T23:32:36Z

    docs($resource): fix typo
    
    'parametrized' -> 'parameterized'
    
    Closes #11026

commit 3f09847b7335569f250ced85c6de3a4c5e35f9cc
Author: Chris Anderson <chris.anderson@byu.net>
Date:   2015-02-10T04:15:26Z

    docs(guide/concepts): remove scare quotes and so-called
    
    So-called is defined as "commonly named" or "falsely or improperly so named".
    The scare quotes are definitely unnecessary, as well.
    It makes it sound like things aren't actually called that,
    or it hints at sarcasm: "He's the so-called 'mayor', but he never does anything!"
    
    http://en.wikipedia.org/wiki/Scare_quotes
    
    Closes #11018

commit 7a52da6c637ab825df2b4c1d2bd90279358d5e80
Author: rwuebker <rlwuebker@gmail.com>
Date:   2015-02-06T23:02:31Z

    docs(guide/controller): improve wording
    
    Closes #11000

commit 5da1256fc2812d5b28fb0af0de81256054856369
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2015-02-20T18:01:44Z

    fix($http): properly access request headers with mixed case
    
    Fixes #10881
    Closes #10883

commit 7fe139af5a3289fdae9e7bde2261d9a02753118a
Author: Kevin Mayo <kevin@mayoind.com>
Date:   2015-02-19T21:35:41Z

    docs(guide/Expressions): add punctuation for clarity
    
    Closes #11107

commit 507ee2d9bac77841681282dfcba9297dda576b41
Author: Igor Minar <igor@angularjs.org>
Date:   2015-02-19T07:17:14Z

    chore(travis): turn on caching for node_modules and bower_components directories
    
    The cache behavior is documented at http://docs.travis-ci.com/user/caching/
    
    This commit also disabled our custom caching via npm-bundler-deps.sh

commit 30b48132e0fb92ea8dd25a9794b4c41a3a81a951
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-17T22:50:03Z

    fix(select): remove unknown option when model is undefined and empty option is available
    
    Closes #11078
    Closes #11092

commit da9eac8660343b1cd9fdcf9d2d1bda06067142d7
Author: Stephen Barker <sbarker4183@gmail.com>
Date:   2015-02-09T20:29:42Z

    feat(ngOptions): add support for disabling an option
    
    This patch adds support for disabling options based on model values. The
    "disable when" syntax allows for listening to changes on those model values,
    in order to dynamically enable and disable the options.
    
    The changes prevent disabled options from being written to the selectCtrl
    from the model. If a disabled selection is present on the model, normal
    unknown or empty functionality kicks in.
    
    Closes #638
    Closes #11017

commit 5b5228675f67c8f5e04c7183c3ef5e71cb2bf08b
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2015-02-17T07:05:43Z

    perf($compile): replace forEach(controller) with plain loops
    
    Closes #11084

commit aaae3cc4160417e6dad802ed9d9f6d5471821a87
Author: Tamer Aydin <tamer.aydin@gmail.com>
Date:   2014-03-09T22:02:59Z

    feat(limitTo): extend the filter to take a beginning index argument
    
    Extend the limitTo filter to take an optional argument for beginning index.
    It provides a slice-alike functionality to manipulate the input.
    
    Closes #5355
    Closes #10899

commit 49b54b0d774ce9c1c1397848bb5d2b4baa8a034b
Author: Artem <flamesoff@users.noreply.github.com>
Date:   2015-02-17T10:42:43Z

    docs(ngRepeat): clarify 'as' microsyntax usage
    
    Closes #11087

commit f6272333127d908b19da23f9cd8a74052711795b
Author: Adam Bradley <adambradley25@gmail.com>
Date:   2015-02-13T03:43:10Z

    fix(templateRequest): avoid throwing syntax error in Android 2.3
    
    Android 2.3 throws an `Uncaught SyntaxError: Unexpected token finally`
    pointing at this line. Change `.finally` to bracket notation.
    
    Fixes #11089
    Closes #11051
    Closes #11088

commit fa0aa83937378cf8fc720c38bcc5c78fc923624e
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2015-02-14T06:49:45Z

    perf($compile): avoid .data when fetching required controllers
    
    Closes: ##11059

commit bd6c04a1125f0d170b67426c245f97737e544319
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-02-13T22:49:33Z

    docs($resource): fix list level
    
    Closes #11055

commit 056a31700803c0a6014b43cfcc36c5c500cc596e
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-12T08:28:13Z

    fix(ngModel): fix issues when parserName is same as validator key
    
    For $validate(), it is necessary to store the parseError state
    in the controller. Otherwise, if the parser name equals a validator
    key, $validate() will assume a parse error occured if the validator
    is invalid.
    
    Also, setting the validity for the parser now happens after setting
    validity for the validator key. Otherwise, the parse key is set,
    and then immediately afterwards the validator key is unset
    (because parse errors remove all other validations).
    
    Fixes #10698
    Closes #10850
    Closes #11046

commit 27fcca9a27f9f02a730ebb0836b2b1ff0dda7412
Author: Rouven Weßling <me@rouvenwessling.de>
Date:   2015-02-13T11:49:18Z

    refactor(ngSanitize): remove workarounds for IE8
    
    Closes #10758

commit 2015ed2341921a4bdc4db765aadcb7ab7a8282c6
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-13T11:49:18Z

    test(ngSanitize): add tests for `decodeEntities`

commit 51faaffdbcc734c55d52ff6c42b386d5c90207ea
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-13T11:09:32Z

    perf(ngOptions): only watch labels if a display expression is specified
    
    #11052

commit 3c6a0e568d1b3bfdfe8e3592895dda8f2d06adc2
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-02-12T01:08:39Z

    chore(ci): make all browserstack tests allowed failures

commit cc744412b3e8d5c5698fe68910fad687dae526fa
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-02-12T01:28:57Z

    chore(ci): update to use the latest sauce connect (4.3 to 4.3.6)

commit c9a4421fc3c97448527eadef1f42eb2f487ec2e0
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-01-07T23:16:15Z

    feat(ngMessages): provide support for dynamic message resolution
    
    Prior to this fix it was impossible to apply a binding to a the
    ngMessage directive to represent the name of the error. It was also
    not possible to use ngRepeat or any other structural directive to
    dynamically update the list of messages. This feature patch ensures
    that both ngMessages can render expressions and automatically update
    when any dynamic message data changes.
    
    BREAKING CHANGE:
    
    The `ngMessagesInclude` attribute is now its own directive and that must
    be placed as a **child** element within the element with the ngMessages
    directive. (Keep in mind that the former behaviour of the
    ngMessageInclude attribute was that all **included** ngMessage template
    code was placed at the **bottom** of the element containing the
    ngMessages directive; therefore to make this behave in the same way,
    place the element containing the ngMessagesInclude directive at the
    end of the container containing the ngMessages directive).
    
    ```html
    <!-- AngularJS 1.3.x -->
    <div ng-messages="model.$error" ng-messages-include="remote.html">
      <div ng-message="required">Your message is required</div>
    </div>
    
    <!-- AngularJS 1.4.x -->
    <div ng-messages="model.$error">
      <div ng-message="required">Your message is required</div>
      <div ng-messages-include="remote.html"></div>
    </div>
    ```
    
    Closes #10036
    Closes #9338

commit 732776f5f3faf638371c3b3e898fe34b548e609a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-12T11:59:15Z

    docs(FAQ): update the zipped file size

commit c211e7a5ad5f1fb8748125f14912aa8715081925
Author: Tobyee <windboyzsj@qq.com>
Date:   2014-12-06T13:04:55Z

    fix(input): create max and/or min validator regardless of initial value
    
    Also adds corresponding tests for ngMin / ngMax.
    
    Fixes #10307
    Closes #10327

commit d6eba21733c6e67e90e3a4763d8d41ad89a73a0c
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-01-23T19:35:20Z

    fix(ngAria): correctly set "checked" attr for checkboxes and radios
    
    Make sure the checked attribute is set correctly for:
    - checkboxes with string and integer models using ngTrueValue /
    ngFalseValue
    - radios with integer models
    - radios with boolean models using ngValue
    
    Fixes #10389
    Fixes #10212

commit 06c39a033e0b8bbefd7e92dca9e1ce18c573562a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-09T10:38:29Z

    chore(CHANGELOG): update to 1.4.0-beta.4 and 1.3.13

commit 9d53e5a38dd369dec82d82e13e078df3d6054c8a
Author: Marcy Sutton <marcy@substantial.com>
Date:   2014-12-19T22:59:52Z

    fix(ngAria): ensure native controls fire a single click
    
    Closes #10388
    Closes #10766

commit 898714df9ea38f9ef700015ced5ddea52f096b77
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-02-04T20:42:04Z

    fix(ngMock): handle cases where injector is created before tests
    
    This caused an exception for people who created an injector before the tests actually began to run. Since the array was initialized only in beforeEach, anyone accessing it before that would throw. This is solved easily but initializing the array immediately.
    
    Closes #10967
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 28114faff4bb6b6ea2c02aa05a4c6918d85af160
Author: izeye <izeye@naver.com>
Date:   2015-02-04T15:46:19Z

    docs(misc/Downloading): change AngularJS version to the latest
    
    Closes #10964

commit cc8755cda6efda0b52954388e8a8d5306e4bfbca
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2015-02-03T23:26:20Z

    fix(sanitize): handle newline characters inside special tags
    
    Handle newlines characters when they are present inside <script> and <style> tags.
    
    Closes #10943

commit 7b7b56d36d68f0f9e0dbfd40c9d070269fdbbfe0
Author: Lukas Elmer <lukas.elmer@gmail.com>
Date:   2015-02-02T18:18:39Z

    chore(docs): fix nav scrolling for non-mobile screens
    
    Closes #10936

commit 9278ae67c6f8195042b673d397554af3ba6d461f
Author: Morris Singer <morrissinger@gmail.com>
Date:   2015-02-02T19:12:43Z

    docs(guide/forms): improve wording
    
    Closes #01937

commit a509e9aa149d0f88cc39f703d539f7ffd4cd6103
Author: dtritus <dtritus94@gmail.com>
Date:   2015-02-04T09:05:23Z

    fix($location): prevent page reload if initial url has empty hash at the end
    
    If initial url has empty hash at the end, $location replaces it with url
    without hash causing an unwanted page reload.
    
    Closes #10397
    Closes #10960

commit c1cf053f379cc8d5295faf169f39d13772c5b9bd
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-03T20:51:30Z

    docs(CHANGELOG): update changelog for 1.4.0-beta.3 and 1.3.12

commit 2e5a7e52a0385575bbb55a801471b009afafeca3
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2015-02-03T17:22:42Z

    fix($parse): handle null targets at assign
    
    When assigning to a sub property of a property that its value is `null`
    then write an empty object to the property that will contain the sub-property

commit 5dfa6305558fe1109880911c928ca7af33804a52
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-02T20:25:20Z

    docs(CHANGELOG): update changelog for 1.4.0-beta.3 and 1.3.12

commit 452d1cd66e8109fd5d19189207ac4be16ad827b5
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-02-02T19:56:27Z

    chore(compare-master-to-stable): support beta release versions

commit c6d8512a1d7345516d1bd9a039d81821b9518bff
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-01-24T21:17:18Z

    feat(filter): support conversion to timezone other than UTC
    
    Closes #10858

commit 2f3633d68f52464c36ea80a9572b03e2cd06bfc9
Author: Chris <chris@anthum.com>
Date:   2015-01-30T23:51:34Z

    docs(guide): update "AngularJS" book link
    
    Added latest 2014 revision "AngularJS: Up and Running" with Amazon link.
    "AngularJS" was previous 2013 version.
    
    Closes #10920

commit 0d424263ead16635afb582affab2b147f8e71626
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-11-23T22:08:33Z

    refactor($parse): new and more performant $parse
    
    Change the way parse works from the old mechanism to a multiple stages
    parsing and code generation. The new parse is a four stages parsing
    * Lexer
    * AST building
    * AST processing
    * Cacheing, one-time binding and `$watch` optimizations
    
    The Lexer phase remains unchanged.
    
    AST building phase follows Mozilla Parse API [1] and generates an AST that
    is compatible. The only exception was needed for `filters` as JavaScript
    does not support filters, in this case, a filter is transformed into a
    `CallExpression` that has an extra property named `filter` with the value
    of `true`.
    
    The AST processing phase transforms the AST into a function that can be
    executed to evaluate the expression. The logic for expressions remains
    unchanged. The AST processing phase works in two different ways depending
    if csp is enabled or disabled. If csp is enabled, the processing phase
    returns pre-generated function that interpret specific parts of the AST.
    When csp is disabled, then the entire expression is compiled into a single
    function that is later evaluated using `Function`. In both cases, the
    returning function has the properties `constant`, `literal` and `inputs`
    as in the previous implementation. These are used in the next phase to
    perform different optimizations.
    
    The cacheing, one-time binding and `$watch` optimizations phase remains
    mostly unchanged.
    
    [1] https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/Parser_API

commit 2003fcf0deb0caae0e354382be9a07a087080ea6
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-30T21:55:46Z

    chore(version-info): silence the HTTP curl to get the cdn version

commit 3130a82b21691deaedbd7ee01ad3e970b386c0a6
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-30T21:24:50Z

    chore(version-info): remove console.logs and fix code style

commit 6a38dbfd3c34c8f9efff503d17eb3cbeb666d422
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-22T17:52:32Z

    fix($compile): do not initialize optional '&' binding if attribute not specified
    
    BREAKING CHANGE:
    
    Previously, '&' expressions would always set up a function in the isolate scope. Now, if the binding
    is marked as optional and the attribute is not specified, no function will be added to the isolate scope.
    
    Closes #6404
    Closes #9216
warning (6,100): Lines 4 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 30e5b52344cbaac3dfe64971299402b4e9cd701c
Author: Henry Zhu <hi@henryzoo.com>
Date:   2015-01-16T03:04:49Z

    style(*): add jscs rule disallowKeywordsOnNewLine: "else"

commit ebde4681bd55683544611a5d358a9be916de1f21
Author: Henry Zhu <hi@henryzoo.com>
Date:   2015-01-30T12:05:11Z

    style(*): add jscs rule requireSpaceBeforeKeywords
    
    Closes #10772

commit ad68a41e8803fdaf66f95df7b963cf35ae846de4
Author: Henry Zhu <hi@henryzoo.com>
Date:   2015-01-30T12:05:11Z

    style(*): add jscs rule requireSpacesInForStatement
    
    Closes #10772

commit 1f3ab484a77d2a425f9c3ce340b09e26956604d1
Author: Henry Zhu <hi@henryzoo.com>
Date:   2015-01-30T12:05:11Z

    style(*): add jscs rule disallowSpacesInCallExpression
    
    Closes #10772

commit d9498a173c61a37cef8d94ed20aea35d8e4ca92b
Author: Henry Zhu <hi@henryzoo.com>
Date:   2015-01-30T12:05:11Z

    style(*): add jscs rule disallowKeywordsOnNewLine: "else"
    
    Closes #10772

commit 29ad3b7f3609dd203ae4fa27f3d04da6868c69cd
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-30T12:05:11Z

    chore(npm): update grunt-jscs to 1.2.0 (jscs to 1.10.0), fix styles
    
    Closes #10772

commit 4bc89bfe6dc50c2b6cb40c051cbc2240db1f1c87
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-30T10:53:34Z

    chore(doc-gen): update to dgeni-packages 0.10.8
    
    Closes https://github.com/angular/dgeni-packages/pull/105

commit 54097f63d53b9988efc24f3a833318f4ba1a500c
Author: Rohit Kandhal <rohit_kandhal@yahoo.co.in>
Date:   2015-01-29T16:19:32Z

    docs(tutorial/step-11): update link to Jasmine matchers
    
    Closes #10909

commit 2264413beb96e390ae20518bc79b35c51569acce
Author: Ian Young <ian@iangreenleaf.com>
Date:   2015-01-29T21:53:56Z

    docs(ngHide): use proper selector when overriding the CSS
    
    The animation selector gives the default styles greater specificity that
    should be matched when overriding.
    
    Closes #10902
    Closes #10913

commit bfcf9946e16d21b55dde50d4d21c71c898b10215
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-01-28T21:38:43Z

    fix(validators): maxlength should use viewValue for $isEmpty
    
    Closes #10898

commit b462f5dcf233a202c4e904c7587feec8401e5990
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2015-01-29T18:16:31Z

    docs($compile,$route): reword "controller alias" to clarify
    
    Clarify that these aliases are identifier names used to reference the controller.

commit bb1c379b36fbb40bfa922dbe13c648c6d96d7a29
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2015-01-19T18:27:20Z

    docs($compile): create new error for "missing controller identifier"

commit 62d514b06937cc7dd86e973ea11165c88343b42d
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-17T15:05:11Z

    fix($compile): respect return value from controller constructor
    
    The return value of the controller constructor is now respected in all cases.
    
    If controllerAs is used, the controller will be re-bound to scope. If bindToController is used,
    the previous binding $watches (if any) will be unwatched, and bindings re-installed on the new
    controller.

commit 35498d7045ba9138016464a344e2c145ce5264c1
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-15T17:30:19Z

    feat($compile): allow using bindToController as object, support both new/isolate scopes
    
    bindToController is now able to be specified as a convenient object notation:
    
    ```
    bindToController: {
      text: '@text',
      obj: '=obj',
      expr: '&expr'
    },
    scope: {}
    ```
    
    It can also be used in conjunction with new scopes, rather than exclusively isolate scopes:
    
    ```
    bindToController: {
      text: '@text',
      obj: '=obj',
      expr: '&expr'
    },
    scope: true
    ```
    
    Closes #10420
    Closes #10467

commit 630b80fc00e1a510d2708fe03684a1ed0a8ad88c
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2015-01-29T21:26:54Z

    chore($controller): don't use `new` for minErr instance
    
    minErr creates a new error anyways, it's not meant to be called as a constructor.

commit dda65e992b72044c0fa0c8f5f33184028c0e3ad7
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2015-01-29T17:13:40Z

    fix($controller): throw better error when controller expression is bad
    
    Previously, the error was a JS runtime error when trying to access a property of `null`. But, it's
    a bit nicer to throw a real error and provide a description of how to fix it. Developer ergonomics
    and all that.
    
    Closes #10875
    Closes #10910

commit e61eae1b1f2351c51bcfe4142749a4e68a2806ff
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2015-01-28T14:59:41Z

    fix($parse): remove references to last arguments to a fn call
    
    This can be an issue if running (and killing) multiple apps/injectors on
    the same page. The `args` array holds references to all previous arguments
    to a function call and thus they cannot be garbage-collected.
    
    In a regular (one app/injector on a page) app, this is not an issue.
    
    Closes #10894

commit 27bf2ce40c5adfb1494d69c9d0ac9cf433834a12
Author: Owen Smith <owen.smith@d2l.com>
Date:   2015-01-08T21:40:19Z

    fix(ngRoute): dont duplicate optional params into query
    
    When calling updateParams with properties which were optional, but
    previously undefined, they would be duplicated into the query params as
    well as into the path.
    
    Closes #10689

commit d729fcf030be1d3ef37196d36ea3bf3249ee3318
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-27T13:50:00Z

    fix(a): don't reload if there is only a name attribute
    
    Closes #6273
    Closes #10880

commit 0baa17a3b7ad2b242df2b277b81cebdf75b04287
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-11-30T14:40:53Z

    feat(ngMocks): cleanup $inject annotations after each test
    
    this will help in detecting unannotated functions both in apps and angular core in case only part of the tests are run with strictDi
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 2ece1c927b63315aebb0159e03d832bb82636b8d
Author: Pablo Villoslada Puigcerber <pablo85@gmail.com>
Date:   2015-01-26T14:54:00Z

    docs(notarray): add error example and code blocks with suggested fixes
    
    Add code examples for the error and the suggested fixes.
    Followup of #10352.
    
    Closes #10872

commit 7602cd5e7e53c4a85428176357492194de00400b
Author: Alex Yursha <alexyursha@gmail.com>
Date:   2015-01-27T16:07:42Z

    docs(guide/location): replace invalid link
    
    Closes #10882

commit 560951e9881b5f772262804384b4da9f673b925e
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-10-25T21:54:07Z

    refactor($interpolate): move standalone functions to the service scope
    
    Closes #10413

commit 1735d5e8d55466b1e010baba0e90742e0be5148c
Author: Agrumas <agrumuldis@gmail.com>
Date:   2015-01-27T10:27:42Z

    chore(i18n): regenerate locales due to closure library update
    
    This includes change to the currency symbol of Lithuania.
    
    Closes #10855
    Closes #10856

commit c88b119ef50fdb56c7a79703717efde8b48d6ae3
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-27T10:27:42Z

    chore(i18n): update closure library to latest
    
    This includes changed to Lithuanian currency and Mynamar Burmese date formats
    
    Closes #10855
    Closes #10856

commit 6cf6a1b97586fe5205ecb8ae42a57d2f7099a4f5
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2015-01-26T23:57:50Z

    docs(CHANGELOG.md): remove reverted `form` change

commit 440c122556a84576abc996e665b79decce796062
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2015-01-26T21:08:32Z

    docs(CHANGELOG.md): add changelog notes for v1.3.11 and v1.4.0-beta.2
    
    Closes #10876

commit f7114d0c1c16ac10c6a9df9c1d369ead828bebbb
Author: cmsdkfz <cuibright@gmail.com>
Date:   2015-01-26T04:55:00Z

    refactor($q): change variable name
    
    Change the variable name to be more accurate describing what it stands for.

commit 9f7c5ceba74a5e22a706b38dc7f538b6199cb89b
Author: Vinti Maheshwari <vinti.uiet@gmail.com>
Date:   2014-11-22T22:04:08Z

    chore(gruntFile): ensure build is run before test:modules
    
    Closes #10188

commit 2f32614378bb343607fa25b1d9b8aa4f9ca2106c
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-25T00:32:06Z

    test($location): ensure that link rewriting is actually being tested
    
    If the link URL is not within the given base URL then the link would not
    be rewritten anyway.
    
    See https://github.com/angular/angular.js/pull/9906/files#r19813651

commit 8b33de6fd0ec0eb785fed697f062763b5c1d8d23
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-11-04T16:15:39Z

    fix($location): don't rewrite when link is shift-clicked
    
    Closes #9904
    Closes #9906

commit d40749caabfbdaf867973bb6e8de75f64902f13a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-24T22:41:29Z

    docs(input): update example to use ngModel best practices
    
    Update the rest of the directives to use object properties for models.
    
    Closes #10851

commit e13224b2dff2cbaeee5cc5845d81b37d4a4839c1
Author: Mark Hoffmeyer <mhoffmeyerdc@users.noreply.github.com>
Date:   2015-01-24T01:00:59Z

    docs(input[checkbox]): update example to use ngModel best practices
    
    It's not required for the example to function, but it prevents scope weirdness/unexpected
    behavior when using directives (especially with ngTransclude!). I think it's a good pattern
    to encourage and might prevent a bug down the road for for people who just scan for the
    monospace font. See
    [Understanding Scopes](https://github.com/angular/angular.js/wiki/Understanding-Scopes)
    for mgModel best practices.
    
    Closes #10851

commit 36a14e65d10e42a6d5c3cbc097d0ca3774efb1ac
Author: Marcin Wosinek <marcin.wosinek@gmail.com>
Date:   2015-01-24T15:58:57Z

    docs(select): link to ngOptions
    
    Closes #10854

commit 6d173aeb5d3ff1289a076e1702550e2b525fbe76
Author: Jake Harclerode <jakobharclerode@gmail.com>
Date:   2015-01-24T08:10:58Z

    docs($httpBackend): enhance readability
    
    Closes #10852

commit d0ceeaa37ea65a1ba22083542471cb5687add09f
Author: samilamti <sami.lamti@gmail.com>
Date:   2015-01-19T13:03:35Z

    docs(guide/Introduction): define CRUD and add punctuation
    
    Added description of what CRUD means.
    Improved readability: Ensured that colons were followed by a capital letter
    and added some sprinkled commas.
    
    Closes #10804

commit dca5fa7b81f7c928c4c1ac46d750f6b05e4f1ccb
Author: Mike Haggerty <ghoti143@gmail.com>
Date:   2015-01-18T03:44:04Z

    feat(openPlunkr): enable ctrl+click
    
    This change allows users to ctrl+click on the "Edit in Plunker"
    button which will set the posted form's target attribute to
    "_blank" instead of "_self" which is the default.
    
    Closes #10641
    Closes #10826

commit cea8e75144e6910b806b63a6ec2a6d118316fddd
Author: Pablo Villoslada Puigcerber <pablo85@gmail.com>
Date:   2014-12-06T17:29:31Z

    fix(filterFilter): throw error if input is not an array
    
    Throw error if filter is not used with an array.
    
    BREAKING CHANGE: Previously, the filter was not applied if used with a non array.
    Now, it throws an error. This can be worked around by converting an object to an array, using
    a filter such as https://github.com/petebacondarwin/angular-toArrayFilter
    
    Closes #9992
    Closes #10352

commit b3a9bd3ae043e3042ea7ccfe08e3b36a84feb35e
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2015-01-05T18:46:58Z

    fix($templateRequest): cache downloaded templates as strings
    
    Fixes #10630
    Closes #10646

commit 31a5b8353ae5f1a5cb283322829880995e877833
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2015-01-12T17:34:24Z

    fix(form): ignore properties in $error prototype chain
    
    Closes #10469
    Closes #10727

commit 301e7aae24a955ddb54244ff45ab31bf2c1ff649
Author: Rouven Weßling <me@rouvenwessling.de>
Date:   2015-01-14T23:08:06Z

    refactor(Angular): inline the only call to sortedKeys()
    
    Closes #10757

commit f2e2b31ece4316930f3ef8610d3b48fe66734bb7
Author: Nick Van Dyck <vandyck.nick@outlook.com>
Date:   2015-01-20T23:06:13Z

    docs(ngMessages): fix typo
    
    Closes #10821

commit 331cac233f56dc7f63ab8ac48de0d40fc7256047
Author: Boshen Chen <boshenc@gmail.com>
Date:   2015-01-18T00:47:14Z

    docs(ngInit): fix code block not being displayed in the note section
    
    Closes #10791

commit 7e3557e96b2a4ba646016f46e96d560b64a017cf
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2015-01-20T19:43:54Z

    docs(CHANGELOG): add changes for 1.3.10 and 1.4.0-beta.1

commit d435464c51d3912f56cfc830d86bfc64a1578327
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2015-01-02T17:27:21Z

    feat($http): provide a config object as an argument to header functions
    
    Closes #7235
    Closes #10622

commit d17fbc3862e0a2e646db1222f184dbe663da4a1f
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2015-01-17T18:32:47Z

    fix(ngController): allow bound constructor fns as controllers
    
    Fixes #10784
    Closes #10790

commit 0db5b21b1d09431535e0c0bf8ac63d4b5b24d349
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2015-01-16T01:51:47Z

    fix($animate): ensure no transitions are applied when an empty inline style object is provided
    
    Closes #10613
    Closes #10770

commit c260e7386391877625eda086480de73e8a0ba921
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-20T16:09:47Z

    fix(ngRepeat): do not sort object keys alphabetically
    
    BREAKING CHANGE:
    
    Previously, the order of items when using ngRepeat to iterate
    over object properties was guaranteed to be consistent by sorting the
    keys into alphabetic order.
    
    Now, the order of the items is browser dependent based on the order returned
    from iterating over the object using the `for key in obj` syntax.
    
    It seems that browsers generally follow the strategy of providing
    keys in the order in which they were defined, although there are exceptions
    when keys are deleted and reinstated. See
    https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/delete#Cross-browser_issues
    
    The best approach is to convert Objects into Arrays by a filter such as
    https://github.com/petebacondarwin/angular-toArrayFilter
    or some other mechanism, and then sort them manually in the order you need.
    
    Closes #6210
    Closes #10538
warning (15,100): Lines 13 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit e5ad6d6ecd22852c67720af946b86de52f5a0a10
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-19T08:19:40Z

    chore(travis): update browsers to the latest version
    
    Update the used browsers to the latest versions available
    
    Closes #10620

commit bd9bc3f828d3003b92226cc61fe5530c9aceeb92
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-19T08:19:20Z

    test(privateMocks): fix for the latest version of Safari

commit 2b8baf7e109ab0bbd35da82170f460644f0297d3
Author: Alexandr Subbotin <kelionweb@gmail.com>
Date:   2015-01-16T15:31:37Z

    refactor($templateRequest): remove repeated decrementation and unnecessary local variable
    
    Closes #10780

commit b8e8c5587f0c28bf4efc12b9e3920ee70e4e354f
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2015-01-18T18:25:34Z

    docs(ngClass): fix jscs style errors

commit 37dd4194785ba1d2791151aee8722668ad458dae
Author: Evan Spiler <evan@evancodes.com>
Date:   2015-01-18T10:47:31Z

    docs(ngClass): fix formatting
    
    Closes #10793

commit 8a433f3cc583220da32d5fd3032bfbb52ebde84d
Author: Robin Andersson <me@robinwassen.com>
Date:   2015-01-18T15:37:29Z

    docs($cookie): clarify return value if no cookie exist
    
    Closes #10794

commit 833ea05abfb6375558f62b140dfd0fab2610512d
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-01-11T17:55:18Z

    test(form): test if $pending inputs are correctly removed
    
    It's a separate test because $pending behaves differently from $error
    - the property is completely removed when no pending inputs / forms
    are left.

commit ca5fcc6f7a842360bbe6286f900fb2e17f280eef
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-01-11T17:53:15Z

    refactor(ngModel): clarify the arguments of $setValidity

commit 2408f2ded5ead6e678c241e38ef474c1fadff92b
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-01-11T17:51:45Z

    fix(form): clean up success state of controls when they are removed
    
    Fixes #10509

commit 1bf1a6203c275c4c92de47cba13aa7f071ac66b5
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2015-01-16T20:23:40Z

    docs(migration): in 1.3, global controllers are disabled by default
    
    Closes #10775

commit 23c8a90d22f7c7b41b5a756b89498ffac828980a
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-01-15T18:58:00Z

    fix($compile): support class directives on SVG elements
    
    Closes #10736
    Closes #10756

commit 0504395c147c9080b07fd4bffbe1d594163de2e0
Author: Marcin Wosinek <marcin.wosinek@gmail.com>
Date:   2015-01-12T11:11:43Z

    docs(design): highlight source button when focused

commit 3831de8a05727d5db9e444208738e709bb9a9af7
Author: Kiran Rao <k.ranrao@gmail.com>
Date:   2015-01-14T05:46:42Z

    docs(CONTRIBUTING): add colons for consistent styling
    
    Closes #10744

commit 40abdaf407457abb8cc42d0641c001e93a6be7b4
Author: campersau <buchholz.bastian@googlemail.com>
Date:   2015-01-11T10:06:33Z

    docs($templateRequest): remove duplicate "the" in return description
    
    Introduced with: 1e5e527c84e2e5e9ed83ceb8e8c9c340c150b960
    
    Closes #10714

commit 3422cbac8086ec17bb952f15b945f410449ff94f
Author: Martin Mouterde <martin.mouterde@zenika.com>
Date:   2015-01-09T14:12:10Z

    docs(date): fix milliseconds syntax description
    
    There is no need to prefix 'sss' with ',' or '.'.
    
    Closes #10680

commit 08035545ed1908401a6ed9e0ed803ca50e6c2b05
Author: anyong <edward.greve@gmail.com>
Date:   2015-01-01T10:14:26Z

    docs(tutorial/0): remind users to refresh page
    
    On line 32-34 after reverting to step-0 and starting the webserver, the
    browser may have already cached the master branch of the app and the user
    will see the master version in their browser. I just added a reminder to
    tell them to refresh the page if this happens!
    
    Closes #10615

commit 9580bc2c2ea40a0f1cc637def8317d8beb57d5c6
Author: Kok-Hou Chia <kchia87@gmail.com>
Date:   2014-12-27T19:30:43Z

    docs(tutorial/7): correct typos
    
    Closes #10587

commit 5a9dde1c271858030fcfc2a1820b339562ed2035
Author: Tyler Morgan <tylermorgan86@gmail.com>
Date:   2014-12-24T02:33:03Z

    docs(guide/Directives): demonstrate how to pass data from isolate to parent scope
    
    It looks like this used to be in the Angular docs as per this thread:
    https://groups.google.com/d/msg/angular/3CHdR_THaNw/AxqKwUw5t0oJ. I recently
    spent some time trying to get this to work and was very frustrated by lack of
    documentation.
    
    Closes #10567

commit 3a1779909834cc0bde72098ec18eb6c24887aec3
Author: Olivier Giulieri <olivier@cyence.net>
Date:   2014-12-22T23:31:11Z

    docs(css): fix position and size of Table of Contents "close" button
    
    Closes #10555

commit 299b3e7e016498813ca7b71a218ad0f29e790394
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-14T20:36:17Z

    chore(release-scripts): split BranchPattern from BranchVersion
    
    The release scripts need the BranchPattern to be of the form: 1.4.* so that
    they can match the version using Regex.
    
    The doc gen scripts need a SemVer pattern that will match beta releases.
    The convention is that 1.4.x is not satisfied by 1.4.0.beta.0

commit 54cae0f1d022d9ca51c9871ade49385619787431
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-14T18:18:29Z

    chore(package.json): increment the branch pattern to 1.4

commit f2e1a930aa5d98f1efe11e0641261762b47a4721
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-13T00:58:55Z

    docs(CHANGELOG): add changes for 1.3.9 and 1.4.0-beta.0

commit ba90261b7586b519483883800ea876510faf5c21
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-12T10:39:13Z

    fix(ngOptions): support one-time binding on the option values
    
    Utilize the $watchDelegate on the watcher used to detect changes to the labels.
    
    Closes #10687
    Closes #10694

commit fc21db8a15545fad53124fc941b3c911a8d57067
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-11T22:16:06Z

    fix(ngOptions): prevent infinite digest if track by expression is stable
    
    Closes #9464

commit 933591d69cee2c5580da1d8522ba90a7d924da0e
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-11T15:59:56Z

    fix(ngOptions): update model if selected option is removed
    
    Closes #7736

commit cf9331ac662d5f4d4a4b8470277b42f3e51595b0
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-11T14:51:50Z

    style(ngOptionsSpec): add extra newline for better formatting

commit 02977c5bab87bceab5a0f8c51525bc21c102f3c8
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-10T22:13:22Z

    test(ngOptions): should not insert a blank option if one of the options maps to null
    
    Closes #7605

commit 9f5ac048d75b115148822425af694bd189aa96f6
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-10T22:00:02Z

    test(ngOptions): should place non-grouped items in the list where they appear
    
    Closes #10531

commit 7fda214c4f65a6a06b25cf5d5aff013a364e9cef
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-04T19:52:38Z

    fix(ngOptions): ensure that the correct option is selected when options are loaded async
    
    **Major reworking of select and ngOptions**:
    
    * The `SelectController` is now used as an abstraction for the `select` and `ngOptions` directives
    to override to get their desired behaviour
    * The `select` directive is completely oblivious to the ngOptions directive now - the `ngOptions`
    directive could be deleted without having to make any changes to the `select` directive.
    * Select related directives (single/multiple/ngOptions) can provide specific versions of
    `SelectController.writeValue` and `SelectController.readValue`, which are responsible for getting
    the `$viewValue` in or out of the actual `<select>` element and its `<option>` children.
    
    BREAKING CHANGE:
    
    When using `ngOptions`: the directive applies a surrogate key as the value of the `<option>` element.
    This commit changes the actual string used as the surrogate key. We now store a string that is computed
    by calling `hashKey` on the item in the options collection; previously it was the index or key of the
    item in the collection.
    
    (This is in keeping with the way that the unknown option value is represented in the select directive.)
    
    Before you might have seen:
    
    ```
    <select ng-model="x" ng-option="i in items">
      <option value="1">a</option>
      <option value="2">b</option>
      <option value="3">c</option>
      <option value="4">d</option>
    </select>
    ```
    
    Now it will be something like:
    
    ```
    <select ng-model="x" ng-option="i in items">
      <option value="string:a">a</option>
      <option value="string:b">b</option>
      <option value="string:c">c</option>
      <option value="string:d">d</option>
    </select>
    ```
    
    If your application code relied on this value, which it shouldn't, then you will need to modify your
    application to accommodate this. You may find that you can use the `track by` feaure of `ngOptions`
    as this provides the ability to specify the key that is stored.
    
    BREAKING CHANGE:
    
    When iterating over an object's properties using the `(key, value) in obj` syntax
    the order of the elements used to be sorted alphabetically. This was an artificial
    attempt to create a deterministic ordering since browsers don't guarantee the order.
    But in practice this is not what people want and so this change iterates over properties
    in the order they are returned by Object.keys(obj), which is almost always the order
    in which the properties were defined.
    
    Closes #8019
    Closes #9714
    Closes #10639
warning (15,100): There are 4 lines in the commit body that are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit eb6cb785df63bdd06c0bccee39ea437baa8f628e
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-01-08T22:48:26Z

    chore(testing): bump protractor to version 1.6.0

commit aa798f123658cb78b5581513d26577016195cafe
Author: Roman Konstantinovich <krom.xr@gmail.com>
Date:   2014-12-11T11:47:46Z

    fix($location): right button click in firefox
    
    When user click right mouse button on links in firefox, browser goes to
    link. See http://jsfiddle.net/kromxr/76fKM/12/
    
    Closes #7984

commit 5a60302389162c6ef45f311c1aaa65a00d538c66
Author: vasileorza <vasile.orza@gmail.com>
Date:   2014-10-21T13:02:07Z

    feat($timeout): allow `fn` to be an optional parameter
    
    Closes #9176
    Close #9723

commit e24f22bdb1740388938d58778aa24d307a79a796
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2015-01-03T19:33:47Z

    fix($templateRequest): propagate HTTP status on failed requests
    
    Fixes #10514
    Closes #10628

commit 371c1e19d8a73c4e5569669966da0ff69b32328d
Author: Jesse Palmer <jesse.l.palmer@gmail.com>
Date:   2015-01-11T08:59:25Z

    docs(app): increment copyright year
    
    Closes #10712

commit 5765061652eee9726c4e44d783b13af96b3880b4
Author: Andrew Joslin <andrewtjoslin@gmail.com>
Date:   2015-01-08T18:30:22Z

    docs(ngMessages): fix typo on messages
    
    The css class `.ng-inactive` applies when there is no message present

commit b146cae02c6345d324b1c53845fb01b783226669
Author: Leonardo Braga <leonardo.braga@gmail.com>
Date:   2014-12-30T01:40:59Z

    refactor(minErr): cleanup the generation of the error message
    
    Removes a "magic number" used multiple times in the code
    Removes unnecessary variables "arg" and "prefix"
    Removed a condition within the "for" loop that generates query string parameters

commit 3353afbb5965885e103b374f481d7d4a197c2122
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-01-09T20:53:04Z

    chore(travis): split out the docs e2e tests into their own travis job
    
    Previously, they were in the 'unit' job to save travis VMs, but this
    was confusing and made it more difficult to track down errors easily.

commit 40cb57c8f6205eb4062b150f829b066d72f9f59c
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2015-01-09T18:23:31Z

    chore(travis): make browserstack unit tests allowed failures

commit ef1a9d2cda4a5e60248bf609938429e0dadff1ff
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2015-01-08T19:02:28Z

    chore(ngModelOptions): remove reference to `angular.copy`
    
    Replaced a reference to `angular.copy` with just `copy`

commit 9c9c6b3fe4edfe78ae275c413ee3eefb81f1ebf6
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2015-01-07T21:48:50Z

    fix(ngModelOptions): allow sharing options between multiple inputs
    
    Closes #10667

commit e079111b33bf36be21c0941718b41cc9ca67bea0
Author: Leonardo Braga <leonardo.braga@gmail.com>
Date:   2015-01-07T05:23:23Z

    fix(ngChecked): ensure that ngChecked doesn't interfere with ngModel
    
    Corrects an issue which occurs when an element's ng-modeol and ng-checked attributes have the same
    value.
    
    Closes #10662
    Closes #10664

commit e1132f53b03a5a71aa9b6eded24d64e3bc83929b
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2015-01-06T10:47:51Z

    fix(ngClass): handle multi-class definitions as an element of an array
    
    Handles multi-class definition as an element of an array
    
    Closes #8578
    Closes #10651

commit ab4b632dbf37024783428c10b0b847d15bc1d75f
Author: Karl <karl.coelho1@gmail.com>
Date:   2015-01-06T12:13:32Z

    refactor(ngMessages): remove unused function argument
    
    Closes #10652

commit 1b704071c8ca142b6aaf841d4f605d49934c98bc
Author: eemmosi <emmanuel.osimosu@gmail.com>
Date:   2015-01-07T11:51:54Z

    docs(tutorial/Routing): improve wording
    
    Closes #10668

commit 647d93338ffa97454079483d89525afa5860ee38
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2015-01-07T13:15:50Z

    chore(benchmark): add ngOptions benchmark

commit 1334b8c8326b93e0ca016c85516627900c7a9fd3
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2015-01-05T18:04:47Z

    fix(dateFilter): ignore invalid dates
    
    Fixes #10640

commit d2a9a163fbf6c9e1274392167ba739364645eb00
Author: Uri Goldshtein <uri.goldshtein@gmail.com>
Date:   2014-01-14T14:35:41Z

    docs(guide/index): add angular-easyfb with Facebook login to login libraries
    
    Merci~
    
    Closes #5792

commit e24d96827628285976526c7e8d91090a90e36322
Author: Bryce Hanscomb <bryce@brycehanscomb.com>
Date:   2015-01-04T06:08:05Z

    style(ngRoute): move comment inside relevant function
    
    This is a functional workaround for https://github.com/6to5/6to5/issues/376
    And makes the comment code-style more consistent with line 143 and line 463.

commit a01ce6b81c197b0a4a1057981e8e9c1b74f37587
Author: Andrey Pushkarev <fealaer@gmail.com>
Date:   2015-01-02T16:26:58Z

    fix(filterFilter): use isArray() to determine array type
    
    In JavaScript, an array is a special type of object, therefore typeof [] returns object.
    Added corresponding unit tests.
    
    Changed condition for array type to isArray.
    
    Closes #10621

commit c66b4b6a133f7215d50c23db516986cfc1f0a985
Author: Marc Laval <mlaval@amadeus.com>
Date:   2014-12-01T12:54:02Z

    fix(ngPluralize): generate a warning when using a not defined rule
    
    When using `ng-pluralize` and a rule is missing, then generate a warning
    
    Fix #10207

commit 349742b3f0ffb4ff771bcd8a8b0ae2abfe00c1e9
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-12-31T13:36:54Z

    test($http): remove unused inject() calls
    
    Closes #10611

commit 1e5e527c84e2e5e9ed83ceb8e8c9c340c150b960
Author: Raphael Luba <raphael@leanbyte.com>
Date:   2014-12-30T06:42:24Z

    docs($templateRequest): fix "returns" description to match code
    
    Closes #10603

commit 1c76bf7e94f4b5ee9d623eee608f83d9891c117d
Author: Mike Sidorov <mikes.ekb@gmail.com>
Date:   2014-12-30T16:14:35Z

    chore(*): add .gitattributes with new lines configuration
    
    Closes #10431
    Closes #10605

commit 6018f5da3fa3fcbf731bb28acdc9c2e342b869f2
Author: Daniel Tsui <danielt213@gmail.com>
Date:   2014-12-29T10:47:49Z

    docs(misc/FAQ): grammatical improvements
    
    -Non-idiomatic use of an expression "from the ground up".
    -Missing commas.
    
    Closes #10593

commit 3616b9b07ced8cccb755f0d156cf39f58d334b53
Author: 袴田 俊輔 <hakamata_shunsuke@cyberagent.co.jp>
Date:   2014-12-26T08:18:06Z

    refactor(ngScenario): use Date.now() for get current Time
    
    Closes #10579

commit d224fe817242c02ce24aec147dae4b75781737fa
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-12-28T19:57:43Z

    docs(input): fix typo
    
    Fix a typo on an example from the `input` directive

commit e9bf93d510a6a0c105d8f5d036ec35c7ce08a588
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-12-28T19:33:31Z

    refactor(*): rename internal function `int` to `toInt`
    
    Renamed the internal function `int` to `toInt` as `int` is a reserved word
    
    Closes #7768

commit 2e721a7914b48a6287cbe78724dc26a7ae0bd06a
Author: mjfroehlich <martin.j.froehlich@googlemail.com>
Date:   2014-12-27T03:22:21Z

    docs(guide/modules): fix minor typos
    
    Closes #10584

commit 4836dacae68106523ebc2295f515002780d4e0c3
Author: OKNoah <oknoah@users.noreply.github.com>
Date:   2014-12-24T21:55:10Z

    docs($http): fix markdown formatting
    
    Closes #10571

commit 0e2ac3cd705c02312e3a91786fc338fa0ab585dc
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-12-28T15:39:51Z

    chore($cache): do not add entry to LRU hash when value is undefined
    
    When adding entries to the cache and the `value` is `undefined`, no
    entry should be added to the `lruHash`

commit 0f9fd2f642ee251e61f8fb80132500c94db5e47a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-12-24T23:17:05Z

    test(input): split tests into smaller files
    
    This is complement to the previous commit.
    It also refactors the input compile helpers to make it cleaner and more
    consistent.

commit deb3cb4daef0054457bd9fb8995829fff0e8f1e4
Author: David Souther <davidsouther@gmail.com>
Date:   2014-12-23T16:16:39Z

    feat(ngMock/$exceptionHandler): log errors when rethrowing
    
    Now the `rethrow` mode will also record a log of the error in the same
    way as the `log` mode.
    
    Closes #10540
    Closes #10564

commit b43fa3bb30e6bff507534468976cc6f163f6fe64
Author: David Souther <davidsouther@gmail.com>
Date:   2014-12-23T15:10:39Z

    test($exceptionHandlerProvider): call `inject()` to run tests
    
    In the current angular-mocksSpec, the tests for $exceptionHandlerProvider
    call `module` to run tests on `$exceptionHandlerProvider.mode()`, but do
    not call `inject()` to pump the module definitions.
    
    Closes #10563

commit 521c12c265f30afcdf4a2a22dbf8d8c37d9d3752
Author: gokulkrishh <krishnangokul9@gmail.com>
Date:   2014-12-22T12:12:18Z

    docs(guide/*): spelling/grammar improvements
    
    Closes #10552

commit 7f5051bb2a9970876c9c32504110abf7372c7e8b
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-22T13:33:10Z

    docs($rootScope): remove erroneous closing parenthesis
    
    Closes #10549

commit 25623b709f7bac2c400a1f52e6a78646144d3fab
Author: Kevin Primat <primatie@primatie.com>
Date:   2014-12-22T07:03:21Z

    docs(guide/location): add missing definite article
    
    The sentence was missing a definite article so was unclear. Added one to clarify.
    
    Closes #10547

commit e4f23c4d25af8ac881c96d55842c8ac2ffd93088
Author: Olivier Giulieri <olivier@cyence.net>
Date:   2014-12-21T10:46:25Z

    docs(guide): fix spaces
    
    Closes #10539

commit 8928d0234551a272992d0eccef73b3ad6cb8bfd1
Author: gdi2290 <github@gdi2290.com>
Date:   2014-12-20T01:11:25Z

    perf(ngStyleDirective): use $watchCollection
    
    Since we are simply watching a flat object collection it is more performant
    to use $watchCollection than a deepWatch...
    
    Closes #10535

commit c95e38c6038f9699ff52b46e638026b35aeb09fd
Author: Robert Haritonov <r@rhr.me>
Date:   2014-12-17T16:33:14Z

    docs(tutorial/12): fix path to jquery in bower
    
    Closes #10504

commit a3c3bf3332e5685dc319c46faef882cb6ac246e1
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-12-21T10:03:26Z

    feat(limitTo): ignore limit when invalid
    
    BREAKING CHANGE: limitTo changed behavior when limit value is invalid.
    Instead of returning empty object/array it returns unchanged input.
    
    Closes #10510

commit 2caec4463290d1c331c8a3f3bcaa20fc9873e5c2
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-12-20T16:04:28Z

    refactor(limitTo): no need for all those checks if we use slice
    
    Closes #10537

commit eae848a712533483a223d49decd12be7ef4243bd
Author: leticialozano <leticia.lozano@codazen.com>
Date:   2014-12-19T23:45:03Z

    docs($http): fix typo
    
    Closes #10534

commit 47a55ca767688fb6e1c5383c1bb0287f3b92f8e9
Author: Brian Ford <btford@umich.edu>
Date:   2014-12-19T21:21:32Z

    docs(changelog): release notes for 1.3.8 prophetic-narwhal

commit 3d78bf3fa8f7a6c7a3c9ab0e1c3ab7046bd83975
Author: sandeep <sandeeppateltech@gmail.com>
Date:   2014-12-18T11:20:05Z

    docs(guide/index): add book Responsive Web Design with AngularJS
    
    This book explores the AngularJS features that can help a developer for building a responsive application.
    
    Merçi beaucoup~
    
    Closes #10513
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 6e80d0ad54e2f2d966c73111767af6332c63d00a
Author: Brian Ford <btford@umich.edu>
Date:   2014-12-18T23:01:51Z

    docs(guide/$location): improve formatting

commit 661f6d9ecf1459ce3b2794c3cde373e17ae83972
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-12-18T18:16:24Z

    fix(orderBy): compare timestamps when sorting date objects
    
    Fixes #10512
    Closes #10516

commit 56a7abd38f7e5f96598d3c310cee183b2c92ec5b
Author: Olivier Giulieri <olivier@cyence.net>
Date:   2014-12-18T05:55:31Z

    docs(guide): fix typo
    
    Closes #10511

commit 7d70dcdab164cbbb72861ba0be4fdff17ce4b0b1
Author: olexme <olexme@gmail.com>
Date:   2014-12-17T10:07:08Z

    docs($animate): fix misleading $animate.cancel example
    
    The given example is wrong, you can't cancel the promise returned by "then"
    since it is not the one originally tracked by "addClass".
    
    Closes #10498

commit 9e6161e579943b2d0431fde6440492b59b54de73
Author: Todd Skinner <todd.skinner@gmail.com>
Date:   2014-12-17T09:55:15Z

    docs($httpBackend): correct grammar
    
    Closes #10496

commit bd28c74c1d91c477a86f10fe36576cba0249e6ef
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-12-11T00:44:36Z

    fix(filterFilter): make `$` match properties on deeper levels as well
    
    Closes #10401

commit cd77c089ba2f4b94ccc74f32f0ffa9fb70851c02
Author: kwypchlo <kwypchlo@gmail.com>
Date:   2014-12-15T23:39:21Z

    perf(limitTo): replace for loop with slice

commit 83f88c1818623a1ba166eb09aa8cac5d604d08fe
Author: kwypchlo <kwypchlo@gmail.com>
Date:   2014-12-15T23:36:25Z

    refactor(orderBy): remove unneeded function wrapping

commit fb2c58589758744c0eef8c2ead3dbcf27a5cf200
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-12-12T16:02:41Z

    fix(filterFilter): let expression object `{$: '...'}` also match primitive items
    
    Closes #10428

commit bdbe4fd34aecdfdbace0541be58d05ea4cffba6b
Author: Kevin Primat <primatie@primatie.com>
Date:   2014-12-16T06:20:03Z

    docs(Angular): improve sentence flow
    
    Closes #10482

commit 0b4e150aa5d1e1e138565dceb488b33b7f877db3
Author: Kevin Primat <primatie@primatie.com>
Date:   2014-12-16T06:10:17Z

    docs(Angular): fix punctuation
    
    Closes #10481

commit e091bb7dbbeb4aa01360e900bf854e6369b38ab0
Author: Jack Kingsman <jack.kingsman@gmail.com>
Date:   2014-12-15T22:33:18Z

    docs(error/badcfg): add missing "but"
    
    Sentence meaning was unclear; added what I assumed should have been a "but"
    
    Closes #10473

commit b62c8584999b2c30681f765dca4584067ad52f3f
Author: marmalade <jacksonhoose@gmail.com>
Date:   2014-12-15T22:04:13Z

    docs(guide/Scopes): fix capitalization
    
    This sentence should begin with a capital 'R', not a lower case one.
    
    Closes #10472

commit 4a18274670cd832933079fa281c0a694561c3bb1
Author: Chi Kei Chan <chikeichan@gmail.com>
Date:   2014-12-15T08:19:08Z

    docs(guide/E2E Testing): add '-' to 'end-to-end'
    
    Closes #10458

commit a5f037d033316ea7fa3d451a04b48d9d3136006f
Author: Chi Kei Chan <chikeichan@gmail.com>
Date:   2014-12-15T05:11:39Z

    docs($templateRequest): fix run-on sentence
    
    The description of $templateRequest contains a run-on sentence that makes it confusing to understand.
    
    ORGINAL: If the HTTP request fails or the response data of the HTTP request is empty then a `$compile` error will be thrown (the exception can be thwarted by setting the 2nd parameter of the function to true).
    
    NEW: If the HTTP request fails or the response data of the HTTP request is empty, a `$compile` error will be thrown (the exception can be thwarted by setting the 2nd parameter of the function to true).
    
    Closes #10456
warning (3,100): Lines 1, 3, 5 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 25152bb218d3e9c7cb883dd138c11c56b1cf2ccb
Author: Alexander Tseung <alextsg@gmail.com>
Date:   2014-12-15T00:06:10Z

    docs(tutorial/index): improve capitalization
    
    Improve capitalization in acronyms for better clarity.

commit 24eb528b0584edcf12fccbe169767395217b6d7b
Author: Aleksey Bobyr <agat00@gmail.com>
Date:   2014-12-14T18:00:45Z

    docs(guide/expression): update diff list between JavaScript and Angular expressions
    
    add paragraphs about function declaration, comma and void operators and
    RegExp to the diff list in the beginning of articule
    
    Closes #10418
    Closes #10452

commit d161cc6b255c33f44829e3df15022119df2d74cd
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-12-11T01:54:05Z

    docs(select): improve formatting and wording
    
    The part about using `select as` and `track by` together was hard to read.
    And it wasn't clear what happens if they're used together.
    
    Closes #10409

commit 85758ce3afc2b3acc4b56593a2136f5673a5c39f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-12-16T07:55:57Z

    docs(CHANGELOG): remove reverted commit

commit 924e68c7d522a1086969f3583d0ce87e59110bc5
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-12T21:20:52Z

    fix(ngAria): trigger digest on ng-click via keypress, pass $event to expression
    
    Minor improvement to ng-click directive from ngAria. Now, if bindings are updated
    during the click handler, the DOM will be updated as well. Additionally, the $event
    object is passed in to the expression via locals, as is done for core event directives.
    
    Closes #10442
    Closes #10443
    Closes #10447

commit f297aa5d0ad0dcf758760e02f13c409c55e48e78
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-12-15T22:14:51Z

    chore(CHANGELOG): update with changes for 1.2.28

commit 337ce67612c4b59fbfc0195f4d6ef15cbb5ebfd8
Author: Brenard Cubacub <bcbcb@users.noreply.github.com>
Date:   2014-12-14T18:23:11Z

    docs(API Reference): fix punctuation
    
    Closes #10453

commit 8b56c08327054f978ee2c42106cb60e41bd8c13b
Author: Todd Skinner <todd.skinner@gmail.com>
Date:   2014-12-15T09:13:43Z

    docs(angular.copy): fix grammar
    
    Closes #10459

commit 32eec670230f1339675a6181ebbb81f66ee68900
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-12-15T19:21:28Z

    chore(CHANGELOG): update with v1.3.7 changes

commit fd1528a6c8920d032af65304e7659171c29106a0
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-12-11T12:48:35Z

    chore(CHANGELOG): add breaking change note for #9757

commit 6cb5fbf5ef276c2999319d49a7b26dde82d3ca89
Author: Chi Kei Chan <chikeichan@gmail.com>
Date:   2014-12-15T09:23:31Z

    docs(error/badname): fix grammatical error
    
    Closes #10460

commit f6644c720e990ef7cfd907ad675c2773deb8c182
Author: Alexander Tseung <alextsg@gmail.com>
Date:   2014-12-15T15:38:37Z

    docs(tutorial/step_08): fix capitalization
    
    Closes #10466

commit 0d9aafba3b28ccbdc66fb92148453f5e2e46221e
Author: Chi Kei Chan <chikeichan@gmail.com>
Date:   2014-12-15T17:57:09Z

    docs(angular.fromJson): replace the word "Thingy"
    
    Replace the word "thingy" with "JSON string" to specify what thingy means.
    
    Closes #10468

commit 0524e92d2eae89b52460ade4a884f9b404da6558
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-12-09T01:29:54Z

    docs(migration): add end to end upgrade info to migration doc
    
    There are a couple of changes to some Protractor tests that need to be made
    when migrating from AngularJS 1.2 to 1.3 - document these in the migration
    guide.
    
    See https://github.com/angular/protractor/issues/1480
    
    Closes #10377

commit 9b96cea462676d123e1b2dd852aedbe3da8fa4a0
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-12-09T21:43:13Z

    feat($rootScope): allow passing `locals` argument to $evalAsync
    
    Closes #10390

commit c90ad96808be350526516626205c3a7d1da79024
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-12-06T06:00:11Z

    fix($parse): a chain of field accessors should use a single getterFn

commit 8e28bb4c2f6d015dfe1cec7755f1ca9b0ecef1f8
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-12-14T00:24:24Z

    fix($compile): use createMap() for $$observe listeners when initialized from attr interpolation

commit ab41e4849370a0541e8c9c312c2516c1b97a422d
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-12-13T19:29:56Z

    docs(dateFilter): fix docs to match implementation for week no formatting
    
    The existing documentation claims that dateFilter determines week no
    according to the ISO8601 standard, but this is not the case as illustrated
    by tests in this PR. More specifically, the implementation deviates from
    ISO8601 in 2 important aspects:
    - impl assumes Sun to be the first day of a week, ISO8601 mandates Mon
    - impl allows weeks 0 (for years starting on Fri, Sat) while ISO8601
    would mark them as a week 52/53 of a previous year.
    
    Fixes #10314
    Closes #10313
    
    Closes #10445

commit ef640cbc2af5794c987e75472c12e63a59590044
Author: Sekib Omazic <sekib.omazic@gmail.com>
Date:   2014-03-25T12:24:06Z

    fix(ngRepeat): allow extra whitespaces in (key,value) part of micro-syntax
    
    e.g. (  aaa  ,   bbb  ) will be accepted by parser
    
    Fixes #6827
    Closes #6833

commit 081fef60b2407c5459b1d266c18d6fe2a34f1044
Author: Ruben Vicario Gonzalez <ruben1@users.noreply.github.com>
Date:   2014-12-14T05:12:03Z

    docs(tutorial/index): improve punctuation
    
    Closes #10449

commit 99d1a438b6669817be42b63f89b50a664490ad47
Author: Wes <wesleytatesmith@gmail.com>
Date:   2014-12-14T02:14:48Z

    docs(Courses): fix syntax issue in developer guide
    
    The courses section should use commas between links to differentiate the instances of each link
    
    Closes #10448

commit 6bd4292c24a0020f28bf7d21d3d6db19dd54bcca
Author: Dan Tennery-Spalding <teachrdan@gmail.com>
Date:   2014-12-14T01:09:16Z

    docs(API Reference): corrected two typos - two missing commas
    
    In the ngAnimate section, there were two commas missing from two sentences. This is inconsistent with the grammar used in the rest of the API documentation and made the document (slightly) more difficult to read. The two sentences are shown below, with the new commas added:
    
    1. "Once defined, the animation can be triggered"
                               ^
                        comma added
    
    2. "Once registered, the animation can be triggered"
                                  ^
                        comma added
    
    Closes #10447
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit e0663312fb6c50f7255cb43459dfb5aa2d1e9da7
Author: Aleksandar Djindjic <djindjic@gmail.com>
Date:   2014-12-12T20:26:14Z

    docs($rootScope): clean up inheritance example
    
    Closes #10441

commit 79b3b8b68643b2e2b692f6fad06f7576a7252be8
Author: Jon Hoguet <jonathan.hoguet@dealer.com>
Date:   2014-12-05T05:54:46Z

    chore($location): use `$window` instead of `window`
    
    Fix one place were there was a reference to `window` and not to `$window`

commit 1b740974f5eb373bed04071d51f908ced7c5a8e5
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-12-12T18:04:47Z

    feat($http): pass response status code to data transform functions
    
    Fixes #10324
    Closes #6734
    
    Closes #10440

commit b9bdbe615cc4070d2233ff06830a4c6fb1217cda
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-12-07T12:53:08Z

    fix($http): only parse as JSON when opening/closing brackets match
    
    Previously, due to weak JSON-detecting RegExp, string like `[...}` and
    `{...]` would be considered JSON (even if they obviously aren't) and an
    expection would be thrown while trying to parse them.
    
    This commit makes sure the opening and closing brackets match. This
    doesn't completely eliminate false positives (e.g. `[]{}[]`), but does
    help reduce them.
    
    Closes #10349
    Closes #10357

commit 8a907eb3ff58c1c782dfdc04e7dc29a6b4349c00
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-12-11T17:52:00Z

    chore(travis): run the build twice (BS and SL)
    
    Temporarily run the each job twice:
    - using BrowserStack
    - using SauceLabs

commit d162f152b881068163e144a66fd5b9b7c916911d
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-12-07T18:46:39Z

    refactor($http): avoid re-creating execHeaders function
    
    The execHeaders function was being re-defined inside mergeHeaders
    function. Additionally it was mutating its arguments.
    
    Closes #10359

commit 40258838031604feecb862afdc6f1f503d80ce4a
Author: Rouven Weßling <me@rouvenwessling.de>
Date:   2014-12-08T22:25:45Z

    fix($http): don't convert FormData objects to JSON
    
    This won't enable FormData uploads in itself, as the Content-Type is automatically set to application/json.
    
    Closes #10373
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit c437d0a4707c84c521996bf49d543943a1eeae0d
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-12-10T00:01:28Z

    docs(CHANGELOG.md): better group changes in 1.3.6
    
    Closes #10392

commit 5d28d196232468bb785fde453f3960e3732266bf
Author: Danny Callaghan <dannycallaghan@gmail.com>
Date:   2014-12-10T08:09:19Z

    docs(guide/Animations): fix punctuation
    
    Closes #10398

commit 7fd2dc11ca502105587e4bccd3267aa6cd08a648
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-09T02:03:48Z

    chore(bower/unpublish.sh): add angular-messages and angular-aria
    
    The unpublish script was not set to unpublish those packages
    
    Closes #10379

commit 63db09753ef6c46cc63e7c523ff41d9f959dfcdd
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-12-08T23:34:47Z

    style(testability): throw a more informative error when getting testability
    
    The angular.getTestability method requires an element parameter to determine
    which Angular application to use. Currently, if the element provided is
    undefined or outside of an Angular app, the error message is 'cannot read
    property get of undefined'. Improving to a more relevant error message.

commit a097aa95b7c78beab6d1b7d521c25f7d9d7843d9
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-09T15:42:09Z

    fix(orderBy): do not try to call valueOf/toString on `null`
    
    8bfeddb5d671017f4a21b8b46334ac816710b143 added changes to make relational operator work as it
    normally would in JS --- unfortunately, this broke due to my failure to account for typeof null
    being "object".
    
    This refactoring attempts to convert object values to primitives still, in a fashion similar to
    the SortCompare (and subsequently the ToString() algorithm) from ES, in order to account for `null`
    and also simplify code to some degree.
    
    BREAKING CHANGE:
    
    Previously, if either value being compared in the orderBy comparator was null or undefined, the
    order would not change. Now, this order behaves more like Array.prototype.sort, which by default
    pushes `null` behind objects, due to `n` occurring after `[` (the first characters of their
    stringified forms) in ASCII / Unicode. If `toString` is customized, or does not exist, the
    behaviour is undefined.
    
    Closes #10385
    Closes #10386

commit b3dfb3835923c9a941f63aa8f709760fd087962a
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-12-07T19:50:08Z

    refactor($http): avoid using closure vars in serverRequest fn
    
    Closes #10361

commit 3b5ba8779730c21897c2f18f5daaec9bc5550951
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-12-07T19:06:43Z

    refactor($http): drop superfluous argument to sendReq
    
    Closes #10360

commit e50002baedfef6aa2e6dace9e55c4e24abb6c1c3
Author: Grzegorz Marzencki <niebadz@gmail.com>
Date:   2014-12-09T10:14:32Z

    docs($resource): fix typo
    
    Closes #10383

commit a8089166f512e5accb7bdeb55524e56fa617fc1d
Author: Brian Scoles <brianscoles@gmail.com>
Date:   2014-12-09T14:20:14Z

    docs(guide/Expressions): fix grammar, flow and punctuation
    
    Closes #10384

commit d8e37078600089839f82f0e84022f1087e1fd3f2
Author: Wesley Cho <wesley@jiff.com>
Date:   2014-11-23T03:21:59Z

    feat($compile): add support for ng-attr with camelCased attributes
    
    SVG attributes are case sensitive and some have upper case letters in them
    This change ensures that we can identify these, when being used with the `ng-attr`
    directive, by encoding upper case letters with a preceding underscore.
    
    For example to apply `ng-attr` to the `viewBox` attribute we could write
    `ng-attr-view_box` - or any of the other variants: `ng:attr:view_box`,
    `data-ng-attr-view_box`, etc.
    
    Closes #9845
    Closes #10194

commit ca4df475e11c45a6c3c7adae6f4b0ecac7a9ba1a
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-09T00:12:15Z

    docs(CHANGELOG.md): remove the `closes ...` from 2dc34a96 notes

commit 02c9dc6e16704edbf9bf5207d09765d69027d7e3
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-09T00:07:42Z

    docs(CHANGELOG): add v1.3.6 changes
    
    Closes #10376

commit c5cba6e9c15aa2d6cd065b4fba7166cc58d37c84
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-10T21:48:55Z

    chore(changelog): add test for addition of trailing newline
    
    Adds tests for the functionality added by #9550.
    
    Closes #10358

commit 924d3c6bfef7b0f1aedae46ce8c88844233f96f5
Author: active-low <gregjhogan@gmail.com>
Date:   2014-12-07T08:39:27Z

    docs(contributing): correct push -f command
    
    `git push -f` needs branch specification
    
    In all cases, please consult the git manpages before consulting angular's contributing guide
    when you need help with git, thx ^^
    
    Closes #10356

commit 41f03e4b02487f145ff5af7bd5762b489ccf2d51
Author: Clark DuVall <clark.duvall@gmail.com>
Date:   2014-12-08T05:49:01Z

    docs(ngView): remove multiple position: relative
    
    Closes #10363

commit facfec98412c0bb8678d578bade05ffef06a9e84
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-09-11T12:02:30Z

    fix(http): preserve config object when resolving from cache
    
    Fixes #9004
    Closes #9030

commit e2d1969d68d935a760fb7ddd5616b2c5ae86da4d
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-12-04T22:19:09Z

    chore(grunt): remove unused code

commit f380cd220c52b225ee4aea56cb5cbeb4748163ca
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-12-04T21:54:02Z

    chore(travis): clean up browserstack/saucelabs scripts

commit 2db0aabee340f1e5554c0d321d263177600aff81
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-12-04T00:00:55Z

    chore(travis): enable both SauceLabs and BrowserStack
    
    Setting env var `BROWSER_PROVIDER` to `browserstack` or `saucelabs`
    determines which browser provider will be used.
    
    This does not affect the build as all jobs are set to use SauceLabs.
    
    Switch to Karma with Socket.io 1.x, which solves some issues(*) with BS.
    Thus removing `config.transports` as it is not used anymore
    (Socket.io 1.x starts with polling and tries to upgrade if available).
    
    (*) folks from BS were fiddling with socket.io configuration to get it stable.
    See https://github.com/dhimil/karma/commit/4c04011850bf66a8a7556cd76ad662c568399481
    This is not necessary with Socket.io 1.x.

commit ee42cfea04e619945b51e8cdcd9c9d5c6176cb77
Author: Ciro Nunes <ciroanunes@gmail.com>
Date:   2014-12-05T12:51:35Z

    refactor(ngAria): remove local camelCase method
    
    Closes #10338
    Closes #10337

commit fbbf6ac161a2087a64d50878b02ed7f618b182cc
Author: Ciro Nunes <ciroanunes@gmail.com>
Date:   2014-12-05T16:34:15Z

    docs(compile): document $attrs.$normalize
    
    Closes #10345

commit a1c5f2b4f043fcbc0a5af3012b074e4cb02fc21a
Author: Clay Anderson <supersonicclay@gmail.com>
Date:   2014-11-14T22:22:56Z

    docs(guide/forms): enhanced form examples to utilize $touched
    
    The "Binding to form and control state" example now makes use of
    control states that were introduced in 1.3.
    For example, users are now informed of validation requirements upon
    clicking 'Save'.
    
    Closes #10066

commit 2d6a0a1dc1e7125cab2e30244e35e97e11802843
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-12-02T20:27:11Z

    fix(ngModelController): always use the most recent viewValue for validation
    
    This fixes issues where a parser calls $setViewValue. This is a common
    strategy for manipulating the $viewValue while the user is entering
    data into an input field.
    
    When the $viewValue was changed inside the parser, the new viewValue
    would be committed, parsed and used for validation. The original parser
    however would run after that and pass the original (outdated) viewValue
    on to the validators, which could cause false positives, e.g. for
    minlength.
    
    Fixes #10126
    Fixes #10299

commit 0c4f9fa574729f066cab2ee4e3feba69bfa00f0c
Author: Mads Konradsen <madskonradsen@gmail.com>
Date:   2014-12-04T20:43:58Z

    docs(ie): remove fixes needed for IE8 since we don't support it now
    
    Closes #10330
    Closes #10316

commit 7ad66527ba0222fba141460dd57dd06719251bf6
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-12-05T11:32:07Z

    docs(guide/migration): add info about change that could break isolated directive usage
    
    Closes #10236

commit f2e7f875e2ad4b271c4e72ebd3860f905132eed9
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-04T19:22:32Z

    feat($$jqLite): export jqLite as a private service
    
    This makes it easy to use jqLite's nicer class API (compared to jQuery) in modules
    like ngAnimate.

commit 40a537c25f70ad556a41bb2d00ea3e257410e9af
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-04T18:38:52Z

    fix(ngAnimate): do not use jQuery class API
    
    jQeury's class API causes problems with SVG elements --- using jqLite in all cases
    prevents issues.
    
    Closes #10024
    Closes #10329

commit cb192293f42f0be4d17598bba39ac1f95982e39b
Author: Brian Ford <btford@umich.edu>
Date:   2014-12-04T20:51:15Z

    docs($animate): improve formatting of inline code

commit 8c3a42cd684245b08054d9c987db80a399837954
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-11-29T10:32:56Z

    refactor($templateRequest): avoid double calls to $templateCache.put
    
    Closes #10265

commit 96e7897fef2a9219d1b56b400074702eaad9c145
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-12-04T12:52:43Z

    docs($location.ihshprfx): remove docs for unused error

commit 2dc34a969956eea680be4c8d9f800556d110996a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-12-03T10:43:21Z

    fix($location): allow hash fragments with hashPrefix in hash-bang location urls
    
    Previously if there was a hash fragment but no hashPrefix we would throw an error.
    Now we assume that the hash-bang path is empty and that the hash is a valid fragment.
    
    This prevents unnecessary exceptions where we clear the hashBang path, say by
    navigating back to the base url, where the $browser leaves an empty hash symbol
    on the URL to ensure there is no browser reload.
    
    BREAKING CHANGE:
    
    We no longer throw an `ihshprfx` error if the URL after the base path
    contains only a hash fragment.  Previously, if the base URL was `http://abc.com/base/`
    and the hashPrefix is `!` then trying to parse `http://abc.com/base/#some-fragment`
    would have thrown an error. Now we simply assume it is a normal fragment and
    that the path is empty, resulting `$location.absUrl() === "http://abc.com/base/#!/#some-fragment"`.
    
    This should not break any applications, but you can no longer rely on receiving the
    `ihshprfx` error for paths that have the syntax above. It is actually more similar
    to what currently happens for invalid extra paths anyway:  If the base URL
    and hashPrfix are set up as above, then `http://abc.com/base/other/path` does not
    throw an error but just ignores the extra path: `http://abc.com/base`.
    
    Closes #9629
    Closes #9635
    Closes #10228
    Closes #10308

commit 10ac5948097e2c8eaead238603d29ee580dc8273
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-11T17:10:29Z

    fix($browser): prevent infinite digests when clearing the hash of a url
    
    By using `location.hash` to update the current browser location when only
    the hash has changed, we prevent the browser from attempting to reload.
    
    Closes #9629
    Closes #9635
    Closes #10228
    Closes #10308

commit 579aa5932473f5b8d5dbe3c26e7b527fb253233b
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-12-03T20:45:47Z

    chore(docs): fix jscs error
    
    Removed a triling whitespace

commit 228281eecc703d1535e2e9871249a4ec8e2d9843
Author: Justin <whayler1@gmail.com>
Date:   2014-12-02T21:02:34Z

    docs($location): improve $location.hash() example
    
    Closes #10300

commit acb066e84a10483e1025eed295352b66747dbb8a
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-11-23T13:27:19Z

    fix(ngMock): allow numeric timeouts in $httpBackend mock
    
    Fixes #4891

commit ed1243ffc7c2cb4bd5b4dece597597db8eb08e34
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-11-23T13:06:45Z

    fix(parse): fix operators associativity
    
    Make the operators `&&`, `==`, `!=`, `===`, `!==`, `<`, `>`, `<=`, `>=`
    follow Javascript left-to-right associativity

commit 3aa5752894419b4638d5c934879258fa6a1c0d07
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-03T18:34:49Z

    fix(orderBy): make object-to-primtiive behaviour work for objects with null prototype

commit 8bfeddb5d671017f4a21b8b46334ac816710b143
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-03T17:59:41Z

    fix(orderBy): maintain order in array of objects when predicate is not provided
    
    In ES262, there are two properties which are used to get a primitive value from an Object:
    
    - valueOf() -- a method which returns a primitive value represented by the Object
    - toString() -- a method which returns a string value representing the Object.
    
    When comparing objects using relational operators, the abstract operation ToPrimitive(O, TypeHint) is used,
    which will use these methods to retrieve a value.
    
    This CL emulates the behaviour of ToPrimitive(), and ensures that no ordering occurs if the retrieved value
    is identical.
    
    This behaviour was previously used for Date objects, however it can be safely made generic as it applies to
    all objects.
    
    Closes #9566
    Closes #9747
    Closes #10311
warning (8,100): Lines 6, 9, 12 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 015111fd79609eb64ed56032617060c4ed4289f6
Author: hartz89 <ryan.hartzfeld@gmail.com>
Date:   2014-12-02T20:51:31Z

    docs(ngTransclude): improve markup consistency
    
    Closes #10298

commit cc0fbe37d4ff5215c2696bc0f0e583b98ddfa3bd
Author: Julien Valéry <darul75@gmail.com>
Date:   2014-12-02T17:14:11Z

    docs($compile): fix spelling
    
    Closes #10296

commit 32806caf1378aa609e1fb29bbbf35cfc5232dd96
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-02T22:22:44Z

    docs(guide/css-styling): form controls are not always input elements
    
    People frequently write custom form controls using the `ngModel` directive, this just
    refactors the text to be more clear that this is possible (imho).

commit 9c113aa4afdca236a1d7e08f668085aebae6a025
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-02T22:15:00Z

    style(guide/css-styling): remove trailing whitespace
    
    Pretty self-explanatory, no mystery here.

commit 9a616eade4386341e51f993fe8824840ea96a8e9
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-02T20:43:03Z

    refactor(toJson): remove breaking change from previous CL
    
    Closes #10297

commit 7daf4e01253258fa3525b6a0f3ace9f2b4224619
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-12-02T20:39:08Z

    test(toJson): add extra test cases for new `pretty` behaviour

commit 1191edba4eaa15f675fa4ed047949a150843971b
Author: Rahul Doshi <rahuld223@yahoo.com>
Date:   2014-10-24T03:28:30Z

    feat(jsonFilter): add optional arg to define custom indentation
    
    also change toJson function to accomodate passing in of number of spaces
    
    Closes #9771

commit c8c9bbc412f00624bd591f33348560ad49ec2038
Author: Philipp Denzler <philippd@gmail.com>
Date:   2014-12-02T21:41:01Z

    docs(guide/Working With CSS): ng-touched/untouched
    
    Add description for ng-touched and ng-untouched CSS classes.
    
    Closes #10302

commit a75537d461c92e3455e372ff5005bf0cad2d2e95
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-11-24T14:32:06Z

    fix(filterFilter): don't match primitive sub-expressions against any prop
    
    Basically, implement the logic detailed in the 2nd point of
    https://github.com/angular/angular.js/pull/9757#issuecomment-63544399

commit 5ced914cc8625008e6249d5ac5942d5822287cc0
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-11-18T15:26:15Z

    fix(filterFilter): ignore function properties and account for inherited properties
    
    Closes #9984

commit a631a759d25e05d54db7c9d519cbcb48d95bdc75
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-11-11T11:29:19Z

    test(filter): test expression object with inherited properties
    
    Related to #9984

commit f7cf846045b1e2fb39c62e304c61b44d5c805e31
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-23T09:59:22Z

    fix(filterFilter): correctly handle deep expression objects
    
    Previously, trying to use a deep expression object (i.e. an object whose
    properties can be objects themselves) did not work correctly.
    This commit refactors `filterFilter`, making it simpler and adding support
    for filtering collections of arbitrarily deep objects.
    
    Closes #7323
    Closes #9698
    Closes #9757

commit 915a891ad4cdcaa5e47e976db8f4d402d230be77
Author: chasefleming <chaseefleming@gmail.com>
Date:   2014-12-02T01:33:53Z

    fix(linky): make urls starting with www. links, like markdown
    
    It's super cool!
    
    Closes #10290

commit 8df47db72f7b0d3d4b491b3d3fc3a4cbd467fd3a
Author: Carson McDonald <carson@ioncannon.net>
Date:   2014-12-02T00:13:21Z

    docs(guide/scope): fix typo
    
    Closes #10289

commit 013b522c9e690665aecb0e0f656e4557a673ec09
Author: Olivier Combe <olivier.combe@gmail.com>
Date:   2014-10-21T11:48:22Z

    feat($injector): print caller name in "unknown provider" errors (when available)
    
    NGEUROPE!!!!!
    
    Closes #8135
    Closes #9721

commit 7c6be43e83590798cffef63d076fb79d5296fba2
Author: Mike Stickel <stickel@desk.com>
Date:   2014-10-12T19:11:19Z

    fix(ngSanitize): exclude smart quotes at the end of the link
    
    When smart quotes are included in content filtered through linky, any
    smart quote at the end of a URL string was being included in the link
    text and the href.
    
    Closes #7307

commit e93710fe0e4fb05ceee59a04f290692a5bec5d20
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-05T13:49:01Z

    fix($location): strip off empty hash segments when comparing
    
    The url is the same whether or not there is an empty `#` marker at the end.
    This prevents unwanted calls to update the browser, since the browser is
    automatically applying an empty hash if necessary to prevent page reloads.
    
    Closes #9635

commit 5481e2cfcd4d136a1c7f45cd4ce0fa1a8a15074d
Author: Marcy Sutton <marcy@substantial.com>
Date:   2014-12-01T22:28:03Z

    feat(ngAria): bind keypress on ng-click w/ option
    
    Closes #10288

commit c6b57f1ec6d8b541c3d6b2019a5ad0544745522a
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-12-01T12:59:09Z

    docs(guide/accessibility): fix dangling links

commit 240e0d5c8eee40130e22d99d92ad2626d4492955
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-12-01T19:54:09Z

    docs(CHANGELOG): add v1.3.5 changes

commit 9fa73cb4e7190b4d00b65f2f8f9f7d37607308ba
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-11-25T21:09:59Z

    fix(select): use strict compare when removing option from ctrl
    
    Otherwise, if the removed option was the empty option (value ''),
    and the currently selected option had a value of 0, the select
    would think that the currently selected option had been removed,
    causing the unknown option to be added again.
    
    Fixes #9714
    Fixes #10115
    Closes #10203

commit f6458826ac974914597a10b0ffdeee3c5d2c62ef
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-11-29T11:29:54Z

    fix($emplateRequest): propagate rejection reason when ignoreRequestError flag is set
    
    Closes #10266

commit ab2531143e3bdc85836902fb5b8de72478e3710e
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-11-29T10:17:52Z

    refactor($templateRequest): simplify filtering out of transform functions
    
    Closes #10264

commit 9a83f9d2fabe0a259c283b7f7cd935e4b36e2b5d
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-11-30T10:00:57Z

    fix(ngMock): annotate $RootScopeDecorator
    
    Fixes #10273
    Closes #10275
    Closes #10277

commit 3f07eb227d7b74bce5103fe7fc19be6ef235b117
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-10T12:32:42Z

    test($location): fix test of `{rewriteLinks:false}`
    
    The test for not rewriting links was invalid and just happened to be
    passing by chance (false-positive).

commit 446e5669a17a310b7ad12c923cf327861707699d
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-10T12:09:29Z

    test($location): fix typo

commit dde613f18ef1e3f10e6678b957423afd3512ca04
Author: Jesse Palmer <jesselpalmer@gmail.com>
Date:   2014-11-30T01:23:55Z

    chore(docs): fix dangling links warning in $http API
    
    Closes #10270

commit e6a2527cdfa6a7ef22ecf6a456e7aa48ddec23ce
Author: Chris Tanseer <chris@christanseer.com>
Date:   2014-11-29T22:13:02Z

    docs($rootElement): fix minor grammatical errors
    
    Closes #10269

commit d0351c4803c289b66468f693c93d33ab0b8d85ee
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-11-29T04:28:39Z

    style(ngHref): make jscs happy ;-;

commit b2b6d74ae5c9ed62ecd1a09a8631aeb90cec8d05
Author: Sagar Ranglani <s.ranglani@gmail.com>
Date:   2014-11-28T02:50:05Z

    docs(ngHref): fix poor paragraph construction
    
    It was bad.
    
    In order to improve the docs, the inclusion of the last sentence would help define `ngHref` well.
    
    Closes #10254

commit 30694c802763d46d6787f7298f47dfef53ed4229
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-11-22T00:33:26Z

    fix(select): fix several issues when moving options between groups
    
    * When an option was moved to a previous group, the group that
    loose the option would remove the label from the controller
    * When an entire option group was removed, the options in the
    group were mot removed from the controller
    
    Closes #10166

commit e5a9b265ba7dacc92321dd83208d2ed6543b794b
Author: Eric Theise <erictheise@gmail.com>
Date:   2014-11-27T17:15:28Z

    docs(tutorial): fix grammar
    
    Should either be "a different version" or "different versions";
    this goes with the latter.
    
    Closes #10249

commit e2b9eccde03d79c02354a91eadb524c527ea39bf
Author: Danny Shekhtman <danielshekhtman@gmail.com>
Date:   2014-11-26T22:52:59Z

    docs(guide): fix typo
    
    Closes #10245

commit 9b3d9656a69a931f4fcd321cedf837661e1e5785
Author: Sugan Krishnan <rgk.sugan@gmail.com>
Date:   2014-11-26T12:06:47Z

    docs($compile): fix grammar
    
    Closes #10231

commit 2ec8d1ffc04e06a39cb1b74a8d675da38e0a1c6b
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-11-26T19:48:49Z

    fix(linky): encode all double quotes when serializing email addresses
    
    When encoding a URL or an email address, then escape all double quotes
    
    Closes #10090

commit 08cd5c19c7a5116e7e74691391fc5e28bfae4521
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-07-19T22:32:27Z

    fix(ngMock): respond did not always take a statusText argument
    
    minor fix so that `respond` can take a `statusText` argument
    even when having status 200 by default
    
    Closes #8270

commit 41dc7d5ebddd62420a81d95dd794f877855bdd70
Author: Or Neeman <oneeman@gmail.com>
Date:   2014-11-25T23:47:17Z

    docs(ngRoute): clarify JSDoc for caseInsensitiveMatch
    
    Closes #10220

commit 0caa5ad83f415df5b31e4da308fbc84b6f678e1b
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-11-26T01:05:26Z

    docs(CHANGELOG): remove * component
    
    Closes #10222

commit 5d36353bc9c4b4e6c96443e7dcb24d86b21ba40f
Author: Mathew Foscarini <mathew@thinkingmedia.ca>
Date:   2014-11-23T18:58:45Z

    docs($compile): fix grammar
    
    Closes #10204

commit 719d5c5fa59ae1617691a0dca02da861fcf5f933
Author: Guillaume Pannatier <guillaume.pannatier@gmail.com>
Date:   2014-11-10T10:53:28Z

    fix($httpBackend): allow canceling request with falsy timeoutId
    
    httpBackend with ngMock browser.defer could never cancel the first deferredFn
    because the timeoutId returned by defer for the first fn is a zero value.
    Compare timeoutId with undefined fix this issue.
    
    Closes #10177

commit 266da340984f62bb280e5cb146d1d126d6ac77bd
Author: Guillaume Pannatier <guillaume.pannatier@gmail.com>
Date:   2014-11-18T10:57:31Z

    test($httpBackend): use browser.defer mock instead of fakeTimeout

commit 9474ec120acc425103516f1018e63ae39d7d629b
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-11-24T23:05:18Z

    docs(CHANGELOG): add v1.3.4 changes

commit 09a9832358960c98392c9df1a9fd9592f59bc844
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-11-22T09:20:26Z

    fix(Angular): properly get node name for svg element wrapper
    
    Fixes #10078
    Closes #10172

commit bf6a79c3484f474c300b5442ae73483030ef5782
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-11-14T07:16:05Z

    perf(*): use Object.create instead of creating temporary constructors
    
    Closes #10058

commit 8ee8ffeba0a5a133fa792745c1019d294ecfcef3
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-09-05T23:40:26Z

    fix(linky): encode double quotes when serializing email addresses
    
    Email addresses can (under certain restrictions) include double quote
    characters. See http://tools.ietf.org/html/rfc3696#section-3.
    
    For example, `"Jo Bloggs"@abc.com` is a valid email address.
    
    When serializing emails to the `href` attribute of an anchor element,
    we must HTML encode these double quote characters. See
    http://www.w3.org/TR/html-markup/syntax.html#syntax-attr-double-quoted
    
    This commit does not attempt to improve the functionality (i.e. regex)
    that attempts to identify email addresses in a general string.
    
    Closes #8945
    Closes #8964
    Closes #5946
    Closes #10090
    Closes #9256

commit 42d09f1772aeb15b3838fd2f18ff8af674cd6777
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-23T15:24:36Z

    docs(NgModelController): clarify the value parameter for $isEmpty

commit 8692f87a4689fa0dd3640f4dcab5c6b6f960489b
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-11-21T19:47:43Z

    fix(input): set ngTrueValue on required checkbox
    
    Fixes #5164

commit 40406e2f22713efbd37ef3eff408339727cb62d9
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-21T19:47:43Z

    fix(input[date]): do not use `$isEmpty` to check the model validity

commit addb4bdd575ff0e4620243471221e9292ab96fdd
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-11-14T01:13:31Z

    chore(docs): regroup version selector options into major branches and latest
    
    Before this change we grouped by the  discontinued stable/unstable distinction.
    
    Closes #10053

commit 7496e8e5b7113f8362f88d52d7731ed84f71e881
Author: Gonzalo Ruiz de Villa <gonzaloruizdevilla@gmail.com>
Date:   2014-11-22T23:38:27Z

    refactor(*): combine sequence of .push() into one statement
    
    Closes #10192

commit 3be6835e0f0ae4c0e8a191b146662cfe7c762670
Author: Shang Heng (Shawn) Wei <shwei@users.noreply.github.com>
Date:   2014-11-22T21:13:55Z

    docs($location): add examples for some methods
    
    Closes #9754

commit 31093426794b75a271a24459eca361f676d76349
Author: Jack Franklin <jack@jackfranklin.net>
Date:   2014-11-22T19:30:16Z

    docs(guide/unit-testing): improve unit testing guide
    
    This commit adds to the unit testing guide:
    
    - an explicit section on additional libraries: Karma, Jasmine and
      angular-mocks and link to the docs for those projects too. Explain the
      benefit and use case for each of these libaries
    - fully featured test examples and add more documentation
      around them, in particular the controller test
    - a clear separation between the section on principles of testing
      and the actual tutorial on writing a test
    
    Closes #8220

commit bb4d3b73a1ccf3dee55b0c25baf031bae5cbb676
Author: Brian Ford <btford@umich.edu>
Date:   2014-11-20T00:57:27Z

    fix(ngModelOptions): preserve context of getter/setters
    
    Many thanks to @NevilleS and @jbedard for collaborating with me on a solution to this!
    
    Closes #9394
    Closes #9865
    
    BREAKING CHANGE: previously, ngModel invoked getter/setters in the global context.
    
    For example:
    
    ```js
    <input ng-model="model.value" ng-model-options="{ getterSetter: true }">
    ```
    
    would previously invoke `model.value()` in the global context.
    
    Now, ngModel invokes `value` with `model` as the context.
    
    It's unlikely that real apps relied on this behavior. If they did they can use `.bind` to explicilty
    bind a getter/getter to the global context, or just reference globals normally without `this`.

commit 764fa869dd8809d494924c23f30ddaa4cac84249
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-11-20T23:57:57Z

    fix($browser): allow chaining url() calls in setter mode
    
    Closes #10157

commit 00b623e86b1b5dcff750c79e3e88b49412184849
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-11-14T22:15:37Z

    docs(ngMaxlength): document what happens on negative/non-numeric values
    
    Closes #9998

commit 92f87b114242b01876e1dc5c6fddd061352ecb2c
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-11-11T09:37:53Z

    fix(ngMaxlength): ignore maxlength when not set to a non-negative integer
    
    This makes the behaviour of maxlength/ngMaxlength more inline with the
    spec.
    
    Closes #9874

commit 5c1fdff691b9367d73f72f6a0298cb6a6e259f35
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-11-11T09:20:39Z

    feat(ngMaxlength): add support for disabling max length limit
    
    Previously, setting the maxlength to a negative number, would make all
    input values invalid (since their length should be less than maxlength,
    which is impossible).
    This commit changes the behaviour of maxlength/ngMaxlength, effectively
    disabling the maxlength validation (always returning true) when maxlength
    is set to a negative number. This is more inline to how the HTML5
    `maxlength` attribute works (both in browsers and according to the spec:
    http://dev.w3.org/html5/spec-preview/attributes-common-to-form-controls.html#attr-fe-maxlength).
    
    Related to #9874
    Closes #9995

commit 93552fed1c6cd2e13f53d45a0a0031a333858d75
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-29T16:16:24Z

    test($route): fix test names

commit b5fbd6a2f6ab7be10210c528696ac8e0403979d5
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-22T10:54:28Z

    chore(favicon): provide retina friendly favicon
    
    See https://github.com/angular/angularjs.org/pull/143

commit 5c43b94fc49c8febab89d78c1c8dd744afcaa89e
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-21T14:42:44Z

    chore(i18n): update locale to CLDR v26

commit 7dd94b959579c62de9c491928e97a0b8250161bb
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-11-19T15:04:26Z

    docs(ngAnimate.$animate): fix classes during the various animation phases
    
    Closes #10124

commit 95f8a8bab0cff27025a795cb00bd1e59b28aaded
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-21T13:51:04Z

    style(ngBind): remove trailing whitespace

commit dc5bba861582d32e7db67be4ec383a14aff9f88d
Author: Tony Rizko <tony@rizkocircle.com>
Date:   2014-11-19T16:37:21Z

    docs(ngBindHtml): fix awkward wording
    
    Fixes #10097
    Closes #10129

commit 16c8f29ef6498991c31671d0dc0072543d156b41
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-21T11:08:22Z

    docs(ngShow/ngHide): add spaces to improve readability of CSS
    
    Closes #10101

commit d3fb8dd77614a1512d1d83e64e4afd10580f9cc1
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-11-19T18:35:57Z

    docs($filter): clarify what is a valid filter name
    
    Also updates the CHANGELOG to add info about this breaking some
    previous invalid uses of $filter
    
    Closes #10054
    Closes #10131

commit 95e03bce7e030b5e14fe3bf171be864f36a43876
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-11-21T05:26:00Z

    style($http): make jscs happy

commit 5388ca5710b6ea1ff984c44ff75ac384036ad440
Author: Dustin Chilson <dustinchilson@users.noreply.github.com>
Date:   2014-11-20T15:14:25Z

    docs($http): describe how to remove a header on a per request basis
    
    Closes #10144

commit 1b275fb00e1606fec1adac7e951d30f84336a747
Author: Brian Ford <btford@umich.edu>
Date:   2014-11-20T23:02:13Z

    chore(scripts): fix 1.2.x tag name

commit 158241e2129b822c3ae2aa4681028dc90cb323e7
Author: Brian Ford <btford@umich.edu>
Date:   2014-11-20T22:26:03Z

    chore(scripts): publish 1.2.x releases to npm with correct tag

commit eab271876cb87c1f5f6c6f29e814fb8fecad87ff
Author: AlexChan <alexander.m.chan@gmail.com>
Date:   2014-10-27T23:50:15Z

    fix(input): call $setTouched in blur asynchronously if necessary
    
    If the model is blurred during an apply it should trigger
    $setTouched asynchronously.
    
    Fixes #8762
    Fixes #9808
    Closes #10014

commit 637d3b47d191eb9353531abfdc9f5460e0eff5ba
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-20T21:25:28Z

    docs($httpProvider): add info about `defaults.cache`
    
    Closes #10134

commit 8ac369e829e0ee6b3e266194f242ef112aa74c37
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-11-19T19:17:07Z

    docs(ngModelController): update wordings, add more general info
    
    The wordings in setDirty etc. were specific to inputs, but ngModelCtrl
    is agnostic to this and the preferred term is 'control'. I also
    added some more info about this to the description, and linked to
    the example that now lives at the bottom of the page.

commit 5c611e898a1a62f1a7b1e0da7bb5a5b08d7f00f6
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-11-20T18:28:02Z

    docs(CHANGELOG): update changelog with 1.2.27

commit e8941c0fe5217d2e705bad8253dc0162aff4c709
Author: IShotTheSheriff <enowacki@gmail.com>
Date:   2014-11-13T21:44:17Z

    feat(ngModelController): add $setDirty method
    
    - extract existing functionality to public method: $setDirty
    - add tests to corresponding changes
    - refactor code to use extracted method
    
    Closes #10038
    Closes #10049

commit bb16759f0bfe50f9b72ed3f2b5e0bf43c3a63080
Author: Toilal <toilal.dev@gmail.com>
Date:   2014-11-19T14:59:40Z

    docs(jqLite): clarify that Debug Data must be enabled for scope/isolateScope methods
    
    Closes #9515
    Closes #10123

commit 2b41a5868aee79e3872ad92db66e30959207d98e
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-11-12T11:38:01Z

    feat(ngPluralize): add support for `count` to be a one-time expression
    
    Closes #10004

commit 637c020f828a7ceeaacf83bb1a54ed3092e6c273
Author: Jamshid Afshar <jafshar@yahoo.com>
Date:   2014-11-17T09:29:22Z

    fix($http): return empty headers, ignore properties in Object prototype
    
    Fix response headers with an empty value Empty response header values are legal
    (http://www.w3.org/Protocols/rfc2616/rfc2616-sec4.html).
    
    The headers getter fn will now only return null if the header property is not an own property.
    
    Closes #7779
    Closes #10113
    Closes #10091

commit f7fde935d51e9141ef968a2646407c9b0dcf7eae
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-11-18T09:49:21Z

    docs($location): fix method-name and typos in `ihshprfx` error
    
    Closes #10106

commit 5f552896ab75ea22746030cc90de8bf95e71691b
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-18T14:24:22Z

    chore(docs): update to dgeni-packages 0.10.7
    
    This update to dgeni-packages fixes some trimIndentation issues
    
    Closes #10101

commit d5968c785389d0d516075979f953d855398eb301
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-18T08:22:58Z

    docs(CHANGELOG): add 1.3.3 changes

commit e3764e30a301ec6136c8e6b5493d39feb3cd1ecc
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-11-12T20:08:39Z

    fix(ngModel): don't run parsers when executing $validate
    
    Previously, $validate would execute the parsers to obtain a
    modelValue for validation. This was necessary, because a validator
    that is called outside of model / view update (e.g. from an observer)
    otherwise might only an undefined modelValue, because a previous
    view update has found a validation $error and set the model
    to undefined (as is tradition in angular)
    
    This is problematic as validators that are run immediately after
    the ngModelController initializes would parse the modelValue
    and replace the model, even though there had been no user input.
    
    The solution is to go back to an older design: the ngModelController
    will now internally record the $$rawModelValue. This means a model
    or view update will store the set / parsed modelValue regardless
    of validity, that is, it will never set it to undefined because of
    validation errors.
    
    When $validate is called, the $$rawModelValue will passed to the
    validators. If the validity has changed, the usual behavior is kept:
    if it became invalid, set the model to undefined, if valid,
    restore the last available modelValue - the $$rawModelValue.
    
    Additionally, $validate will only update the model when the validity
    changed. This is to prevent setting initially invalid models other
    than undefined to undefined (see #9063)
    
    Fixes: #9063
    Fixes: #9959
    Fixes: #9996
    Fixes: #10025
    
    Closes: #9890
    Closes: #9913
    Closes: #9997
    Closes: #10048

commit 4d4e6036a9bdb1a119959f3227fb330fd337d78c
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-11-17T17:31:08Z

    chore(docs): add favicon to docs app

commit 4d885cbd626caf42922ff5917fbd81afc3cc2086
Author: samuel durand <samueld@cakesolutions.net>
Date:   2014-11-17T09:59:47Z

    docs($anchorScrollProvider): remove repeated word
    
    Closes #10093

commit eec2020518d4e988d962a2da545e880783f99f7d
Author: Brian Westrich <bw@mcwest.com>
Date:   2014-11-16T15:19:59Z

    docs(tutorial/step-5): include sort and filter in json view experiment
    
    Closes #10082

commit e80053d91fd7c722e092a23d326384de2e552eb6
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-17T07:14:32Z

    fix($rootScope): handle cyclic references in scopes when creating error messages
    
    Use the new private function `stringify` to convert scope values to strings,
    since this can cope with cyclic references and other oddities.
    
    Closes #10085

commit fa12c3c86af7965d1b9d9a5dd3434755e9e04635
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-17T07:07:43Z

    fix(ngRepeat): support cyclic object references in error messages
    
    Now that `minErr` can cope with objects that cannot be normally stringified
    to JSON, just pass the error arguments straight through without trying to
    stringify them first.
    
    Closes #9838
    Closes #10065
    Closes #10085

commit cf43ccdf9b8665a2fd5d6aa52f80cb2d7c9bb7e2
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-17T07:07:43Z

    fix(minErr): stringify non-JSON compatible objects in error messages
    
    Fix the JSON stringification to output a more meaningful string when an
    object cannot be normally converted to a JSON string, such as when the
    object contains cyclic references that would cause `JSON.stringify()`
    to throw an error.
    
    Closes #10085

commit a9352c19ce33f0393d6581547c7ea8dfc2a8b78f
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-10-18T20:40:41Z

    feat($location): allow to location to be changed during $locationChangeStart
    
    Closes #9607
    Closes #9678

commit 6f19a6fd33ab72d3908e3418fba47ee8e1598fa6
Author: Jakub Hampl <kopomir@gmail.com>
Date:   2014-11-04T19:22:52Z

    fix($http): don't parse single space responses as JSON
    
    Closes #9907

commit f30163e63a9efe2254e435aa643d2cf69f9e8182
Author: Kent C. Dodds <kent+github@doddsfamily.us>
Date:   2014-11-08T21:54:36Z

    docs(nav): highlight current nav-index-listing
    
    Color the current nav-index-listing item dark red
    to make it easier to know where you are.
    
    Closes #9970
    Closes #9974

commit 6604c2361427fba8c43a39dc2e92197390dfbdbe
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-13T14:51:56Z

    fix(select): ensure the label attribute is updated in Internet Explorer
    
    Only changing the `<option>` text value is not enough to trigger a render
    change in IE. We need to explicit update the `label` property too.
    
    Closes #9621
    Closes #10042

commit 195deca6e21faf870f6e69b867264a206d8a6649
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-13T14:51:56Z

    test(select): refactor option elements expectations to use `toEqualOption` matcher
    
    By using a new matcher our tests become less brittle with respect to unimportant
    extra attributes.

commit 85eb9660ef67c24d5104a6a1921bedad0bd1b57e
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-11-03T19:37:20Z

    fix(ngPattern): match behaviour of native HTML pattern attribute
    
    From https://html.spec.whatwg.org/multipage/forms.html#attr-input-pattern
    
    > The compiled pattern regular expression, when matched against a string, must have its start
    anchored to the start of the string and its end anchored to the end of the string.
    
    Closes #9881
    Closes #9888

commit d81ff8885b77f70c6417d7be3124d86d07447375
Author: David Stensland <me@terite.com>
Date:   2014-11-13T00:49:20Z

    fix(ngMock): call $interval callbacks even when invokeApply is false
    
    Make ngMock.$interval behave like ng.$interval
    
    Closes #10032

commit eca14d98a43896be7f010fa6cf0f7ca31529a5a2
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-11-14T16:11:39Z

    chore($q): make jscs happy
    
    jscs loves to be happy and does not love trailing whitespace.

commit 22ecbc50f49e731f398bcca4965227defa898b17
Author: Bernie Telles <btelles@gmail.com>
Date:   2014-11-14T04:58:40Z

    docs($q): explain what the $q service does in description
    
    Explain what the $q service does in description, instead of origin document.
    
    The original explanation was less accessible to people new to promises and JS in general.
    
    Closes #10056

commit be6920b356ce9fe4bd02e34691b575f72962db10
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-11-14T14:53:41Z

    test(orderBy): add test cases for ordering array-like objects
    
    Closes #10060

commit 8eabc5463c795d87f37e5a9eacbbb14435024061
Author: Karol Wypchło <kwypchlo@gmail.com>
Date:   2014-11-06T14:07:21Z

    perf(orderBy): copy array with slice instead of for loop
    
    Use array slice method to copy entire array instead of a for loop
    http://jsperf.com/new-array-vs-splice-vs-slice/54
    
    Closes #9942

commit 0bbc6ee4812a8587b73c9c0f9c858c66badb29f6
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-11-12T19:39:33Z

    docs($route): fix description of the caseInsensitiveMatch property
    
    Closes #10028

commit 381b185117c9bcf549e0297037f9dcffbb96c896
Author: Blaise Kal <blaisekal@gmail.com>
Date:   2014-11-12T10:22:06Z

    docs(guide/expressions): replace curly quotes with straight quotes in code example
    
    REAL QUOTES HAVE CURVES
    
    Closes #10017

commit fa0d8c47c3050a5732291bcaa77e086bb3ad8569
Author: Henrique Ramos Limas <henrique.ramos.limas@gmail.com>
Date:   2014-11-11T22:45:28Z

    docs($controller): mention "controller as" syntax
    
    Closes #10011

commit b7afd11d26d65b9f3a09cc60dd47216a8b2b0986
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-11-07T21:13:31Z

    refactor($parse): don't use bind-once interceptor for non-bind-once expressions
    
    Side-effects:
      - Logic for allOrNothing watches now lives in $interpolate rather than $parse
    
    Credit to @jbedard for idea to remove $watch interceptors craziness from $interpolate. Even though
    it technically didn't actually work, it was worth a shot, and helped clean things up a bit. Go team!
    
    Closes #9958
    Closes #9961

commit 8582088b36dacc4901695847b6693061c22e3296
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-11-11T19:40:57Z

    docs($q): remove IE8-specific notice
    
    Closes #10008

commit 5e78af769e68f7f4079b2ff0a81c2b4db508cc0f
Author: codef0rmer <amit.2006.it@gmail.com>
Date:   2014-11-08T13:44:01Z

    docs(guide/Index): add book AngularJS UI Development
    
    Matthias and I wrote a book on AngularJS which might be helpful for Angular developers.
    
    Merci~!
    
    Closes #9971

commit ebc3b7b1c361b6b9e9f8bff5579614e2019fa222
Author: Dim <dallegoet@gmail.com>
Date:   2014-11-11T11:19:36Z

    docs(minerr/unpr): fix code example
    
    Closes #10000

commit 0462ee6659bd464227bc71e9507cb75f243bd9cb
Author: yarsh <yar.shap@gmail.com>
Date:   2014-11-05T20:20:59Z

    docs(ngModelOptions): minor grammer error
    
    Closes #9928

commit 9cc6835819667351352bfbbf02b72bf075cabb1b
Author: rsperberg <rsperberg@gmail.com>
Date:   2014-11-03T23:00:55Z

    docs(guide/Conceptual Overview): change "a" to "an" before "ng-controller"
    
    Closes #9895

commit 41b36e689c39700ba90a3aed9da4603ed3739699
Author: Nicholas Albion <nalbion@yahoo.com>
Date:   2014-10-29T23:30:42Z

    docs($compile): bindToController clarification
    
    It was not clear that `bindToController` is a boolean.
    
    Closes #9835

commit 2abea7514a6a4c79a1ed72398ac9e550934c401b
Author: Justin <justincyork@gmail.com>
Date:   2014-11-10T17:00:05Z

    docs(select): minor markdown syntax fix
    
    Half the sentence was being highlighted as code.
    
    Closes #9983

commit f157d02793f7a3d1fc9a72c17d24844f1e2edc6b
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-11-09T22:31:24Z

    docs(ngModelController): clarify parse errors
    
    Closes #9952

commit e21b6ff3ff75f054a09e314d5b2762e9b31b6349
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-11-08T16:33:04Z

    style(*): add rule requireSpacesInConditionalExpression
    
    Closes #9973

commit 50e72fcae143ffa9f519a435278a1319e2cdb5c0
Author: Arjunkumar <tk120404@users.noreply.github.com>
Date:   2014-11-06T10:40:06Z

    docs(guide/migration): typo fix
    
    spell check propery to property
    
    Closes #9937

commit b84e62bd28d3b1d7f5c8c03829a88b9eb9e48c9c
Author: micellius <micellius@gmail.com>
Date:   2014-11-08T06:46:13Z

    docs(CHANGELOG): ohmygosh they're different ohmygoshohmygosh
    
    Align versioning format
    
    Closes #9968

commit b6fd184a93937765a7a5d13de8e676880ea75fa5
Author: Igor Minar <igor@angularjs.org>
Date:   2014-11-08T01:09:44Z

    docs(CHANGELOG): add a security note to the 1.3.2 log

commit 1db9e617cef49fe4f72aa2d9b1bf7b4eea9ab05c
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-11-07T19:11:10Z

    docs(CHANGELOG): slight fixup

commit 0918f146e4f917b2305d73a2a7be363532799b62
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-11-07T19:09:32Z

    docs(CHANGELOG): add v1.3.2 changes

commit 6dfd938bbce37312b45fc68fc270c2cac5a73bc2
Author: Brian Ford <btford@umich.edu>
Date:   2014-10-30T21:08:41Z

    docs(guide/index): link to security

commit e5939394117917ec7b25758e0ee368b08696af80
Author: Brian Ford <btford@umich.edu>
Date:   2014-10-30T20:48:59Z

    docs(security): add security doc

commit 9e305948e4965fb86b0c79985dc6e8c59a9c66af
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-11-06T21:29:53Z

    fix(select): use strict comparison for isSelected with selectAs
    
    Closes #9639
    Closes #9949

commit ed99821e4dc621864f7e2d9a6b5305fca27fb7fa
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-10-29T15:08:16Z

    fix($parse): stateful interceptors override an `undefined` expression
    
    When using `$parse` with a stateful interceptor and the expression
    is `undefined`, then return the result from the interceptor
    
    NOTE from Igor: this is not the best solution. We need to refactor
    this and one-time + $interpolate code to properly fix this. @caitp
    is on it. See discussion in the PR.
    
    Closes #9821
    Closes #9825

commit e057a9aa398ead209bd6bbf76e22d2d5562904fb
Author: Chirayu Krishnappa <chirayu@chirayuk.com>
Date:   2014-11-07T00:41:18Z

    fix($parse, events): prevent accidental misuse of properties on $event

commit e676d642f5feb8d3ba88944634afb479ba525c36
Author: Chirayu Krishnappa <chirayu@chirayuk.com>
Date:   2014-11-04T03:14:58Z

    fix($parse): add quick check for Function constructor in fast path

commit 7a4df50480ce6cfc02170d3f7b87940632220c97
Author: rsperberg <rsperberg@gmail.com>
Date:   2014-11-03T23:14:45Z

    docs(guide/concepts): spell "Angular" with cap "A", fix typos
    
    In these two instances, Angular was spelled with a lower-case "a." All occurrences should be spelled
    consistently.
    
    Compound adjectives preceding the noun they modify should generally be hyphenated (cf Chicago Manual
    of Style, 6.40), e.g., "so-called directives."
    
    Closes #9896

commit 6550198003c3f54cc635facb9340e2d6c16406c6
Author: Adir <adiramsalem@hotmail.com>
Date:   2014-11-06T18:42:59Z

    docs(guide,tutorial): fix outdated Protractor API link
    
    Link to the gh-pages deployment of protractor docs, it's much easier on the eyes.
    
    Closes #9946

commit 187e43185dfb1bce6a318d95958c73cfb789d33c
Author: Marcy Sutton <marcy@substantial.com>
Date:   2014-10-29T21:32:26Z

    feat(ngAria): announce ngMessages with aria-live
    
    By including the `ngAria` module, `ngMessages` will automatically include the aria-live
    attribute with an assertive voice, allowing validation messages to be spoken throuhg a
    screenreader.
    
    Closes #9834

commit 91834bcf378744c7115bf1fbd769773ee0e3c59f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-11-05T19:59:52Z

    test($compile): use `ngMock.Scope.$countChildScopes()`

commit 841c0907556f525dbc4223609d808319fe0dd7e2
Author: Dave Longley <dlongley@digitalbazaar.com>
Date:   2014-10-14T16:52:04Z

    fix($compile): do not rebind parent bound transclude functions
    
    The `$compile` public API documentation indicates that
    a transclude function may be passed as a second parameter, but
    it was not clear that this is **not** the same function that is given
    to directive link functions as the `transcludeFn` parameter.
    
    We would like to be able to pass in a transclude function the public
    linking function that is returned from `$compile` if we wish to, for
    example, use lazy compilation inside a directive.
    
    Doing so, however, highlighted two bugs:
    
    * First, the transclude function would get rebound, incorrectly, changing
    its scope from its original binding.
    * Second, the `containingScope` would not be updated and the wrong
    `$parent` would be assigned to the `transcludedScope` resulting in a
    memory leak.
    
    This patch fixes both of these issues.
    
    It also converts various private optional positional parameters on `publicLinkFn`
    into an `options` parameter, which is an object hash. The new `options`
    parameter is documented as part of the public API.
    
    Thanks to @lgalfaso, @tbosch, and @petebacondarwin.
    
    Closes #9413

commit da960544f1ab14ca6620f1f9eb6d52efd1bda04a
Author: Kent C. Dodds <kent+github@doddsfamily.us>
Date:   2014-11-04T19:36:18Z

    docs(guide/Running in Production): ng-strict-di
    
    Adding note about Strict DI mode.
    
    Closes #9908

commit 74981c9f208b3617cbf00beafd61138d25c5d546
Author: Igor Minar <igor@angularjs.org>
Date:   2014-10-28T19:54:32Z

    feat(ngMock): decorator that adds Scope#$countChildScopes and Scope#$countWatchers
    
    When writing tests it's often useful to check the number of child scopes
    or watchers within the current current scope subtree. Common use-case for advanced
    directives is to test that the directive is properly cleaning up after itself. These
    new methods simplify writing assertions that verify that child scopes were properly
    destroyed or that watchers were deregistered.
    
    Closes #9926
    Closes #9871

commit 56138bdd63fb192062bd494858ee9eb05d31ca3c
Author: danielmbarlow <danielmbarlow@gmail.com>
Date:   2014-11-05T13:15:09Z

    docs(tutorial/step_12): small change to overview
    
    The bullet points at the beginning of the article were a little hard to understand because they
    didn't follow the grammatical form of the preceding articles. I hope these small modifications make
    it a little easier for someone else to read.
    
    Closes #9922

commit 0ccc4fcd891c7a18f0c4be544ef92bb4f4f0dd57
Author: danielmbarlow <danielmbarlow@gmail.com>
Date:   2014-11-05T07:23:24Z

    docs(tutorial/step_05): explain need for $httpBackend.flush in tests
    
    There is an excellent explanation for the need for this in the documentation that may be helpful to
    tutorial users, so I added a link to it.
    
    Closes #9919

commit b7e2b01bb5f427e4477edb03d9972216bb2799b2
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-11-04T19:43:16Z

    chore(ci): update protractor to version 1.4.0

commit 0c19482d033f592fb9f341187c0a5d2e313e79cc
Author: Tobias Gesellchen <tobias@gesellix.de>
Date:   2013-12-04T19:29:53Z

    chore(.gitignore): ignore IntelliJ IDEA module files
    
    Ignore IntelliJ IDEA modules files in the git repository
    
    Closes #5273

commit 0f7bcfdf93f041f741e094bb2e269368730d971f
Author: Tero Parviainen <tero@teropa.info>
Date:   2014-10-24T17:09:24Z

    docs(guide/scope): describe watch depths
    
    Describe and visualize the three watch strategies: By reference, by collection items, and by value.
    
    Closes #9388

commit 9a26ab587011055cf95857f399c5bfa6a92f509d
Author: Loring Dodge <loringdodge@yahoo.com>
Date:   2014-11-03T19:50:09Z

    docs($route): replace comma with "and"
    
    Remove a comma and replace with "and" on line 444
    
    Closes #9889

commit d906ed3100c1c834425bd88872f02d6a63fec48f
Author: jbnizet <jb@ninja-squad.com>
Date:   2014-11-01T13:23:46Z

    docs(input): replace dateTimeLocal by datetime-local
    
    Fixes #9856
    Closes #9870

commit 0b16d10d2d6c7e0f04e0551998ffd306a7adc7dd
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-10-31T19:10:09Z

    docs(ngValue): clarify the limitations of ngValue and option elements

commit e0198c1cda768e8711fc182b4f42643ba11cad04
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-10-31T19:25:33Z

    docs(ngModelController): add $name property

commit e69c1806a8c03b3db39bc13f0219a909997a3c95
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-11-01T22:11:51Z

    style(routeSpec.js): make jshint happy

commit b4770582f84f26c8ff7f2320a36a6b0ceff6e6cc
Author: cmichal <cmichalb@gmail.com>
Date:   2014-10-21T14:33:47Z

    fix(ngRoute): allow proto inherited properties in route params object
    
    copy route params with angular.copy before using angular.extend which looks only for enumerable own
    properties
    
    Closes #8181
    Closes #9731

commit 2a2fd14c0881789680c8760a3586a03f4fbd9422
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-31T21:45:31Z

    docs(guide/Forms): clarify ngModel behavior for validation
    
    Bueno!
    
    Closes #9866

commit e4eb382f2d8fa14ea757207f4b153ff338fea725
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-31T17:39:04Z

    docs(changelog): add release notes for 1.3.1 spectral-lobster

commit ed6e91b31824b57a084b33b4fc7f869c8d5909be
Author: Ryan Smith <0ryansmith1994@gmail.com>
Date:   2014-10-31T12:22:29Z

    fix($animate): properly handle class resolution when element data is missing
    
    Closes #9636

commit 7b7b082125f12d4681b81d9b4772d15346d2073e
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-10-31T16:14:47Z

    chore(ci): fix broken sauce connect download url

commit 3831e45a7d414cfa44297856689bd9added929f5
Author: eltacodeldiablo <smiley.we@gmail.com>
Date:   2014-10-27T01:34:18Z

    chore(.editorconfig): remove settings for ngLocale after change to scripts

commit 018991f8c829e3454c0cc2a08d9aefb38f0f7974
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-26T02:05:25Z

    chore(build): exclude generated files in src/ngLocale from jscs check
    
    The robots don't generate super-clean code ._.

commit c77f5d1a29a2d459247294bebd8e370da98e8a5b
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-26T01:48:15Z

    chore(travis): reorder linting tasks to after unit tests

commit 030101a43a5af69679b438969cccd0121e1576ae
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-24T23:42:48Z

    style(*): add numerous JSCS rules to unify code-styles in the tree
    
    Changes:
    
      - add rule requireSpaceBeforeBlockStatements (require space before brace when opening block statement)
      - add operators to rule disallowSpaceAfterPrefixUnaryOperators (no space after prefix inc/dec ops)
      - add rule disallowSpaceBeforePostfixUnaryOperators (no space before postfix inc/dec ops)
      - add rule disallowSpacesInsideArrayBrackets (array literals no longer padded with spaces)
      - add rule requireCommaBeforeLineBreak (line can't start with comma token)
      - add rule validateLineBreaks (require LF linebreaks)
    
    Closes #9792
warning (5,100): Lines 3 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 2a0254e1816b64c1235e3d71af1eefe5466d1fe3
Author: Uri Goldshtein <uri.goldshtein@gmail.com>
Date:   2014-10-30T15:04:41Z

    docs(guide/index): add link to angular-meteor
    
    Bueno!
    
    Closes #9844

commit ce20dd06fe196bdcc0d1b0c9d2d271f90aea21fc
Author: Tim Raymond <xtjraymondx@gmail.com>
Date:   2014-07-15T11:44:23Z

    docs(ngValue): replace input[select] with option for clarity
    
    It is impossible to create an `input[select]`, so it appears
    the intention here was actually `option`.
    
    Fixes #7994
    Closes #8203

commit d7a78e420adad0869cf811ea14a6d801695dbfa0
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-14T18:10:52Z

    docs(select): add more notes about ngRepeat and clean up style
    
    Closes #9592

commit 4b4098bfcae64f69c70a22393de1f3d9a0d3dc46
Author: Juan Gabriel Jimenez Campos <juangabreil@gmail.com>
Date:   2014-10-21T14:08:21Z

    fix(select): assign result of track exp to element value
    
    Fixes a regression where the option/select values would always be set to
    the key or index of a value within the corresponding collection. Prior to
    some 1.3.0 refactoring, the result of the track expression would be bound
    to the value, but this behavior was not documented or explicitly tested. A
    cache was added in order to improve performance getting the associated
    value for a given track expression.
    
    This commit adds one explicit test for this behavior, and changes several
    other trackBy tests to reflect the desired behavior as well.
    
    Closes #9718
    Fixes #9592

commit c3b3b90bc9c6b59305227709d5eee085b267e569
Author: Ralph Samuel <theralphsamuel@gmail.com>
Date:   2014-10-29T07:35:55Z

    docs(guide/Scopes): add "the" in front of "DOM" on line 42
    
    Closes #9818

commit b4db713cde8539d118c9bbae91c4ded1979b0ebf
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-28T19:06:11Z

    fix(jenkins): reset baseUrl in protractor conf
    
    Commit 22b817ec11f7ab1a81342a4b60acd644a3f2a8c3 changed the url
    used by protractor in all docs tests to prepend "build/docs", which
    was already set to the `baseUrl` in `protractor-jenkins.conf`. This
    commit just changes the protractor config's `baseUrl` to adapt
    to the changes in the spec files.
    
    Closes #9783

commit df3d7396544ddaf3a5c7cf08b81e08301a072141
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-27T13:49:06Z

    docs(guide/*): fix typos and links
    
    Fix some typos and link-errors introduced in
    https://github.com/angular/angular.js/commit/d1ccf176351cda2b49599374c7d4ba594796012f.
    
    Related to #9786
    Closes #9800

commit 99ec8d66c554ca0120c5c6a5edf66e65704144f9
Author: ChristianKohler <kohler.christian@gmail.com>
Date:   2014-10-27T12:37:51Z

    chore(docs): clarify comment which was copy&paste from dgeni example
    
    It makes people happy, so why not
    
    Closes #9798

commit d1ccf176351cda2b49599374c7d4ba594796012f
Author: Brian Ford <btford@umich.edu>
Date:   2014-10-27T11:26:43Z

    docs(guide/*): improve explanation of strictDi
    
    Closes #9786

commit c3fcbbd7500c35cfb2764f6430bb841db1fc80c0
Author: Brian Ford <btford@umich.edu>
Date:   2014-10-27T09:51:02Z

    docs(guide/services): use array annotation in example

commit 29d727210de72b1a136546530790aa054139ca0f
Author: Brian Ford <btford@umich.edu>
Date:   2014-10-27T09:24:07Z

    docs(guide/bootstrap): link to batarang

commit 875f8f6557e2835e8a3aa8dc249e0eb65008ecb0
Author: Christian Liebel <git@liebel.org>
Date:   2014-10-25T07:37:38Z

    test(ngSanitize): fix test descriptions
    
    SVG attribute test splitted, descriptions changed accordingly
    
    Related to #9770
    Closes #9787

commit f34c1ff53f4f161b0d50ea19ff57ea4e712ffec4
Author: Judy Tuan <judytuna@gmail.com>
Date:   2014-10-24T14:35:09Z

    docs(misc/Develop): update required Java version

commit 54ddca537ea26d6256eaf96e01e1416e44baf69e
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-25T07:39:01Z

    chore(docs/search): ensure that default search goes to API first
    
    Closes #9736

commit 3df9de2e31661edae6f547827339e4ae156442e0
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-10-20T22:07:39Z

    chore(npm): add cheerio to npm shrinkwrap
    
    Closes #9706

commit 4d12812bb4b8ffd04e6587f075b5c5036b612ac6
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-10-20T22:02:10Z

    refactor(tests): remove some duplicate conditions
    
    Closes #9706

commit 42f7c80bb66f5b365313def598cf24d593f9e4bc
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-10-20T21:51:50Z

    chore(tests): remove redundant file
    
    Closes #9706

commit 7574dd25d93c082a500478a23dfec16174d4b43f
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-21T11:58:06Z

    style(filterSpec): fix white-space and newline inconsistencies
    
    Closes #9765

commit e780eeee27f468bed0a339cf6fbb74cadf7a76fe
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-24T00:35:34Z

    test(ngSanitize): enhance test regarding the `xlink:href` attribute
    
    Closes #9770

commit 36666f6fade5bebc8ca5f77a928e01078313d78b
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-23T20:29:52Z

    chore(compileSpec): make jscs happy
    
    Broke because 40bbc9817845bf75581daee5d0ec30980affb0f5 landed before d3b1f502e3099d91042a1827a006ad112ea67d36
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 94f5a285bfcf04d800afc462a7a37a3469d77f1a
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-22T02:09:20Z

    fix(i18n): rename datetimeSymbols to be camelCase

commit 7f65f97919be5b8dcb18176df814eb30db28ea05
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-21T01:59:40Z

    style(*): add rule requireSpacesInFunction beforeOpeningCurlyBrace
    
    This rule enforces a space after the curly brace
    for function declarations, anonymous function expressions,
    and named function expressions.

commit 922162853b40bd1170a56352ee99f61963607ab9
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-21T01:16:44Z

    style(*): add rule disallowSpacesInFunctionDeclaration beforeOpeningRoundBrace

commit 655fccce3ad52fd85fd3a5624e187f6ac6675664
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-21T01:00:22Z

    style(*): add disallowSpacesInNamedFunctionExpression beforeOpeningRoundBrace

commit 40bbc9817845bf75581daee5d0ec30980affb0f5
Author: Gabriel Monteagudo <gabrielmaldi@hotmail.com>
Date:   2014-10-21T15:33:12Z

    feat($compile): allow $watchCollection to be used in bi-directional bindings
    
    an asterisk can be specified in the binding definition to use $watchCollection instead of $watch.
    e.g. scope: { prop: '=*' }
    
    Closes #9725

commit 9ad6c77568a6d4bdf761de1b741edc5ee081f87d
Author: Olivier Louvignes <olivier@mg-crea.com>
Date:   2014-10-21T14:53:15Z

    docs($animate): describe how to avoid conflicts with 3rd party CSS frameworks
    
    Closes #8569
    Closes #9722

commit cfe7b0e9efbcbc4d6dafef568895be265842c071
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-23T10:02:54Z

    docs(ngShowHide): use local bootstrap CSS

commit acbd302efbaaf0fb4d1d714e21955aa597dcbe3e
Author: alindberg <alindber@yahoo.com>
Date:   2014-10-22T18:05:12Z

    docs(tutorial/tutorial): instructions to install `npm` on debian
    
    Additional package required for a Debian install
    
    Closes #9749

commit 531a8de72c439d8ddd064874bf364c00cedabb11
Author: Pablo Villoslada Puigcerber <pablo85@gmail.com>
Date:   2014-10-21T11:57:48Z

    fix($observe): check if the attribute is undefined
    
    Check if the attribute is undefined before manually applying the function because if not an
    undefined property is added to the scope of the form controller when the input control does not
    have a name.
    
    Closes #9707
    Closes #9720

commit d488a894668839f35cc0635abdc8ff24cdd93963
Author: Martin Hochel <hochelmartin@gmail.com>
Date:   2014-10-21T14:29:46Z

    docs($http): document $httpProvider.interceptors in $httpProvider documentation
    
    ☆.。.：・゜☆ HASHBANG #NGEUROPE ☆.。.：・゜☆
    
    Fixes #9366
    Closes #9728

commit 3635721ce4f8c226901bc4d32bed62e9430c140a
Author: Nehil Jain <jain.nehil@gmail.com>
Date:   2014-10-22T02:36:44Z

    docs(guide/expressions): add commas to run-on sentences to make them clearer
    
    Closes #9738

commit e9c5be58abdffe1904639ba04a70cf616e5ec7b6
Author: Cyril Lakech <cyril.lakech@adeoservices.com>
Date:   2014-10-22T12:16:36Z

    docs(form.FormController): add date parse error tokens to FormController.$error
    
    ☆.。.：・゜☆  Closes #9743 ☆.。.：・゜☆

commit 5d7763ebf999abd95eaedc83b081ff023008261b
Author: marcin-wosinek <marcin.wosinek@gmail.com>
Date:   2014-10-22T11:28:54Z

    docs($templateCache): clarify inline template
    
    Current doc doesn't state required tag location clear enough. It was
    [stack overflow|http://stackoverflow.com/a/16125138] where I've found that requirement
    
    Closes #9741

commit 0a380b42641880c3c0ed1c7e74b381258f1960d1
Author: Jackson Ray Hamilton <jackson@jacksonrayhamilton.com>
Date:   2014-10-22T04:41:26Z

    docs(guide/bootstrap): close script tag
    
    Closes #9739

commit 52ceec2229dc132b76da4e022c91474344f2d906
Author: Michal Cieplucha <cmichalb@gmail.com>
Date:   2014-10-21T09:41:19Z

    fix(templateRequest): allow empty html template
    
    allow empty html template and not throw error
    
    Closes #9581

commit 89c57a8761820b8e7ab363e1bebe794417fe8ea7
Author: Dwayne Crooks <me@dwaynecrooks.com>
Date:   2014-10-20T17:41:38Z

    docs(ngModel.NgModelController): remove extra 'to'
    
    Closes #9702

commit 2240c113f5657171e4dd2ea792221298924608a7
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-15T17:58:24Z

    chore(tests): implement e2e test harness outside of docs app
    
    Included:
    
    - A sample test fixture
    - A sample test
    - Server middleware to serve the E2E harness
    - Convenient test helpers to simplify loading the right fixture
    
    Closes #9557
    Closes #9527

commit fc56c9b3cc9c4c9cda602dd23d87a50af59f5235
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-15T17:54:45Z

    chore(package.json): add cheerio dependency
    
    It's tinier than jsdom, and seems to work okay for generating the fixtures.

commit 22b817ec11f7ab1a81342a4b60acd644a3f2a8c3
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-19T09:28:52Z

    chore(docs): fix path to docs-app e2e tests
    
    These tests are not generated by dgeni and so needed to have the paths
    to the pages updated manually.
    
    Closes #9680

commit 762713e660439e0b32dae386fad6d2c5d7297161
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-19T09:28:03Z

    chore(docs): configure the base path for protractor tests in examples
    
    Updates to dgeni-packages 0.10.5 which supports this configurability.
    Change the dgeni config and protractor config so that we can have protractor
    tests that are hosted outside the build/docs folder.
    
    Provides support for https://github.com/angular/angular.js/pull/9557#discussion_r18977324

commit d97b427656aee08e38541e65e7750783fdfb399a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-20T13:20:46Z

    docs(error/$injector/modulerr): add info about not monkey-patching `ng`
    
    Closes #7709
    Closes #9692

commit 303610c7439c05f9d75235de89d3b11cef78788a
Author: Po Chen <chenpaul914@gmail.com>
Date:   2014-10-20T11:50:26Z

    docs(guide/location): fix a typo
    
    Closes #9693

commit a7f886e6c81554823c44cf08e918d475bb9b8fb7
Author: lguyot <luc.guyot@epfl.ch>
Date:   2014-10-20T09:26:45Z

    docs(tutorial/step-11): remove excess words
    
    Closes #9690

commit 483ce91da28cc623926308f32c4816589ded26bc
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-20T01:12:23Z

    style(*): add disallowSpacesInsideParentheses rule to jscs
    
    Closes #9685

commit 31ec9f14ef68027cb9c5d12c16465af909af2d2d
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-20T00:24:53Z

    style(*): add validateParameterSeparator rule to jscs
    
    Closes #9685

commit 8b921617e932632ac3cc10c661436f417febc032
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-19T22:24:01Z

    style(*): add disallowTrailingComma rule for objects and arrays
    
    Closes #9685

commit e4ce0ddda58e7d7cc4738f1a9a7bb9c9211a2f7c
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-19T22:00:05Z

    chore(jscs): alphabetize jscs rules

commit e1c0a8e642eac80380d3332b5fbd68007e8edeec
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-20T09:32:06Z

    docs(guide/introduction): remove ambiguous "code-behind" jargon
    
    This commit tries to remove the jargon and explain in plain English what
    it means to add "code-behind" via a directive.
    
    Closes #9684

commit 998c61cbe0f8bde4f54563a927b6ade3610b11f4
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-19T10:51:09Z

    chore(docs): copy the correct docs assets
    
    The docs images had been duplicated in
    
    ```
    docs/img/
    ```
    
    and
    
    ```
    docs/app/assets/img
    ```
    
    This commit fixes the gulp build to use the doc images from `docs/img` and
    removes the duplocates from `docs/app/assets/img`
    
    Closes #9655

commit 146440c5b2f7cd5e7a92a8c1516a297789ce6999
Author: Brian Ford <btford@umich.edu>
Date:   2014-10-17T13:31:59Z

    chore(grunt): do not rewrite gif urls

commit ed3f799b5c43f36cd162f3cdcdbdb43c33abde07
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-18T23:48:33Z

    style(*): disallow space after object keys, other rules
    
    add `disallowSpaceAfterObjectKeys` and associated changes.
    add `disallowMixedSpacesAndTabs` (no files changed)
    add `disallowMultipleLineStrings` (no files changed)
    
    Closes #9679

commit b64b9ea02c51c78a74ea43ff0047498a37acc804
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-19T09:58:32Z

    docs(guide/directive): clarify directive matching example
    
    Closes #9311

commit e5c53b393bddba1d716193634f705b60d3e20663
Author: Starojitski <starojitski@gmail.com>
Date:   2014-10-17T19:39:14Z

    docs(tutorial/step-2): add missing span elements
    
    In Lession 1 template has phone names within `span` element, while in
    lession 2 the name is directly within the wrapper `div`
    
    Closes #9670

commit accb22d64455bc73f5a417f56a12d35e9207fde0
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-17T23:45:20Z

    style(*): enforce spaces after keywords, add spaces
    
    Closes #9677

commit 1785251eab2e2f5719054777eeacca4becd5f76f
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-10-17T23:07:49Z

    refactor($sce): don't depend on $document
    
    The $sce dependency on $document was added in 64241a5 because it was thought
    it's not possible to easiy use the msie variable in this module. This was
    changed in 45252c3, though so it's no longer needed to depend on $document.
    
    Closes #9671

commit fe58238e354e972db2ecebb2e7ace0e2fd923d54
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-17T22:27:26Z

    chore(.jshintrc): make jshint happy due to 1bd473e

commit 1bd473eb4587900086e0b6b308dcf1dcfe9760d9
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-14T18:51:29Z

    fix($templateRequest): ignore JSON Content-Type header and content
    
    Normally, if there is a Content-Type header with the string "application/json", or else the content
    looks sort of JSON-y, $http will attempt to deserialize the JSON into an object. $templateRequest
    is intended to request markup, and as such should never attempt to parse JSON, regardless of the
    headers or shape of the content.
    
    Closes #5756
    Closes #9619

commit 9078a6ae37d9938af4b92a387f9b3833ea3e281b
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-10-15T18:54:42Z

    docs(guide/form): shorten line lengths for better readability

commit e9dcec0c5d4c4f636815dc87c5f7890334045017
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-10-13T20:48:15Z

    docs(guide/forms, input): add information how to modify built-in validators
    
    Closes #5757
    Closes #7798

commit d5457bb83b1bb948416e99bf2d62bf97bce257d4
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-10-13T21:29:23Z

    docs(guide/forms): update custom validation section with $validators

commit 036871df5ea9777b15dc6f7ddb03bdafa9c1f122
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-10-13T20:13:46Z

    docs(input): clarify input and ngModel behavior

commit c06e12276b2e5d08aaf7e5eb8edd912fb4708e00
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-10-13T19:51:51Z

    docs(guide/forms, ngModel): update list of css classes

commit 4aaf47534e62b9c54121fbc98bb898c7fd3e1ae8
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-09-04T21:17:26Z

    docs(ngModel): clarify usage of formatters / parsers and $setValidity

commit 502bb648ff8e8250d29c65c9690500c6a3b40e92
Author: Kim Pettersen <kim.a.pettersen@gmail.com>
Date:   2013-12-09T23:39:55Z

    chore($locale): add quotation marks to reserved keyword "short"
    
    Although the "short" keyword was pulled as a reserved word from ES5, compilers like
    YUICompressor still treat it as reserved and may break.
    
    See 7.6.1.1 of ES5 spec for updated reserved words: http://www.ecma-international.org/publications/files/ECMA-ST-ARCH/ECMA-262%205th%20edition%20December%202009.pdf
    
    Closes #5320
warning (6,100): Lines 4 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 6cba9c5e7c22dcedb585c16719f081d5fddeccaf
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-10-17T20:06:55Z

    refactor(ngScenario): remove redundant msie variable

commit 45252c3a545336a0bac93be6ee28cde6afaa3cb4
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-10-17T12:52:00Z

    fix($sce): use msie instead of $document[0].documentMode
    
    this is important so that people can mock $window without having to add stuff that angular uses internally into it
    
    Closes #9661
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit d7f84e2d7fb29353b723554e2cd4fcb772f44ba2
Author: Henry Zhu <hi@henryzoo.com>
Date:   2014-10-14T21:07:55Z

    chore(jscs): update jscs and update deprecated rules
    
    Updated grunt-jscs and deprecated rules:
    requireLeftStickedOperators and requireRightStickedOperators.
    
    Fixes #9429
    Closes #9616

commit c2fb4b6986c13e6484f646ad732c1470d2c353db
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-15T07:35:21Z

    test($resource): enhance test-case to verify correct behaviour
    
    Previously, the test-case verified that calling `toJson()`, would remove
    the `$promise` and `$resolved`, but not that other `$`-prefixed properties
    would not be removed.
    
    Closes #9628

commit 8b2f1a47b584ceb98689f48538a2af73cd65dfd8
Author: Karol Wypchło <kwypchlo@gmail.com>
Date:   2014-10-15T08:05:33Z

    fix(loader): fix double spaces
    
    Fix double spaces in return statement. Double spaces between return and
    returned value brake minification process of some minifiers (bug found on JSMin
    https://github.com/mrclay/jsmin-php).
    
    Closes #9630

commit fb1b202f38092fd7dbc2feda8085c9cb19dbfed5
Author: Brian Ford <btford@umich.edu>
Date:   2014-10-16T22:17:28Z

    docs(guide/forms): improve readability and formatting

commit 47e15aa2b4c657210c3c36813915b6c1c40f3f33
Author: Daniel Luz <dev@mernen.com>
Date:   2014-10-16T02:12:35Z

    docs(ngEventDirs): update remarks on behavior
    
    The event directives haven't stopped propagation by default in a long time.
    If that behavior is desired, the handler may use the provided `$event` to call:
    
        $event.stopPropagation();
    
    Closes #9640

commit 22407a9296bfd4d2c5578474873288b3e6ceb950
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-10-16T10:36:45Z

    refactor(jqLite): remove a duplicate DOMContentLoaded handler attachment

commit fc70a98be4fd2eba585cd97316ad9a61771e9362
Author: Andrey Taritsyn <taritsyn@gmail.com>
Date:   2014-10-15T17:46:07Z

    refactor($compile): simplify regular expressions
    
    Closes #9637

commit 49d03a5b2ec59f8466cb4babf78336f005e66f50
Author: Alex Norton <sandig@gmail.com>
Date:   2014-10-15T09:43:39Z

    docs(guide/directive): fix typo

commit 02aa4f4b85ee15922a1f2de8ba78f562c18518d0
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-10-13T19:34:36Z

    fix(testability): escape regex chars in `findBindings` if using `exactMatch`
    
    Move the function to escape regexps to Angular.js, fix the link, and use it in
    the $$testability service.
    
    Closes #9595
    Closes #9600

commit 69bf2f02d0ccda6e775e7a45cc64d3d222e8d899
Author: Ciro Nunes <ciroanunes@gmail.com>
Date:   2014-10-14T02:46:23Z

    docs(ngModel): fix anchor text
    
    Closes #9604

commit fd375c5d4612b8638fed99929d8ef8ca9312df18
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-14T08:01:57Z

    chore(CHANGELOG): fix name of jqLiteDocumentLoaded function
    
    The newly added private jqLiteDocumentLoaded function is referred to as
    jqDocumentComplete (due to a wrong commit message).
    
    Closes #9610

commit 28661d1a8cc3a8454bad7ae531e027b1256476c9
Author: HeberLZ <heberlopez@gmail.com>
Date:   2014-10-10T22:57:47Z

    fix($parse): support dirty-checking objects with null prototype
    
    Objects created with `Object.create(null);` do not have a `valueOf` method unless
    they supply one themselves. To accomodate these, Object.prototype.valueOf is
    used when the type of the value is "object", and the `valueOf` property is not
    a function (E.G. it's not in the object at all).
    
    Closes #9568

commit 7f4d24c6fa06b387cc4f3c9502cd58babde6b16b
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-10-11T19:58:38Z

    chore(npm): update npm dependencies
    
    Some of previous dependencies versions (e.g. Karma) didn't work with
    Node 0.11.14, see:
    https://github.com/karma-runner/karma/pull/1182
    
    The only dependencies not updated in this commit are:
    
    1. grunt-jscs-checker: its
    rules have changed a lot so it will require more work to use the newer
    version
    2. gulp-jshint: the update breaks docs linting, it requires investigation
    
    Closes #9571

commit 399a7afafefb8818f255d5b9e6a42b2b57aabf97
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-13T22:27:20Z

    docs(changelog): add release notes for 1.3

commit f277c568375aaedf52d397b76cb5c9ea688fa62c
Author: spaceribs <spaceribs@gmail.com>
Date:   2014-10-12T22:32:49Z

    docs(directive): add an example showing `templateUrl` functions
    
    Related to #2895

commit 02be700bda191b454de393f2805916f374a1d764
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-10-11T01:46:42Z

    feat($animate): introduce the $animate.animate() method

commit e5f4d7b10ae5e6a17ab349995451c33b7d294245
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-09-08T04:19:22Z

    feat($animate): allow $animate to pass custom styles into animations
    
    $animate now supports an optional parameter which provides CSS styling
    which will be provided into the CSS-based animations as well as any
    custom animation functions. Once the animation is complete then the
    styles will be applied directly to the element. If no animation is
    detected or the `ngAnimate` module is not active then the styles
    will be applied immediately.
    
    BREAKING CHANGE: staggering animations that use transitions will now
    always block the transition from starting (via `transition: 0s none`)
    up until the stagger step kicks in. The former behaviour was that the
    block was removed as soon as the pending class was added. This fix
    allows for styles to be applied in the pending class without causing
    an animation to trigger prematurely.

commit 0f6aa104136eda84eebc682c3875fc0a9bb3fde0
Author: Lucas N. Munhoz <ln.munhoz@gmail.com>
Date:   2014-10-10T19:38:50Z

    docs($httpBackend): add module declaration for best understanding
    
    According with the Issue #9537. This module declaration in the test is very important. When I started to test in angular I copy and paste this code to see how it works, and I get this `module undefined error`, and just after read some blog posts I figure out that this line is essential for testing your module. So, for best understanding of begginers this can be very helpful.
    
    Closes #9563
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 8b568d7c38f9c99b2270671c0ce81cc1b823371e
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-13T14:27:45Z

    test(currencyFilter): fix disambiguous locator warning in e2e tests
    
    The e2e tests for the `currencyFilter` issued the following warnings:
    > warning: more than one element found for locator by.binding("amount | currency:"USD$"")
    This commit removes the warnings by locating the elements by ID and not by
    binding.
    
    Closes #9593

commit 520db0ca7e73a01e34dddab8079f41b243947345
Author: Pavel Pomerantsev <pomerantsevp@gmail.com>
Date:   2014-10-13T11:02:34Z

    refactor(ngAnimate): remove unused function argument
    
    Closes #9585

commit 4a855121749e862ef61710886a132e66abaf0b56
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-10-13T17:04:00Z

    refactor($browser): more test coverage around history.state manipulation
    
    Check that pushState is not invoked if $browser.url() and $browser.state()
    is passed to $browser.url setter.
    
    Also, a minor refactor in $browser.url code and $browser specs.
    
    Refs #9587

commit 28133cbd2a2b969def7184cab345689c351fb68a
Author: alirezamirian <alireza.mirian@gmail.com>
Date:   2014-10-13T12:46:34Z

    docs($compile): tiny grammar correction
    
    Closes #9590

commit b747d3bf4b35cd46aca31f62bfbdae43850a2dff
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-10-11T00:47:35Z

    refactor($animate): clean up core $animate code

commit c44fc6d811e3b6fd4deae90c2a02bed19210190c
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-10-11T00:43:47Z

    refactor($animate): use $animate.$$setClassImmediately to save code

commit 1efaf3dc136f822703a9cda55afac7895a923ccb
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-10-13T11:12:49Z

    fix($browser): account for IE deserializing history.state on each read
    
    IE 10-11+ deserialize history.state on every read, causing simple comparisons
    against history.state always return false. Account for that caching
    `history.state` on every hashchange or popstate event.
    
    Also:
    1. Prevent firing onUrlChange callbacks twice if both popstate and hashchange
    event were fired.
    2. Fix the issue of routes sometimes not firing the URL change in all browsers.
    
    Closes #9587
    Fixes #9545

commit 393c1c7c20db5f50c70777027d144293f46a896e
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-10-13T14:44:22Z

    chore(jqLite): remove leftover attachEvent/detachEvent from tests

commit 874cac825bf29a936cb1b35f9af239687bc5e036
Author: Tero Parviainen <tero@teropa.info>
Date:   2014-10-12T10:34:14Z

    fix($parse): stabilize one-time literal expressions correctly
    
    Change `oneTimeLiteralWatchDelegate` to use the last value in the
    digest cycle to check if the literal value is stable

commit 57f804a4ed769a302d7a78490dc0592c8f74a825
Author: Omede Firouz <ofirouz@palantir.com>
Date:   2014-10-09T21:06:24Z

    refactor($interpolate): cleanup switch statement, curlies unnecessary
    
    Closes #9530

commit a708632c9f0c7018e9739d90e7da0991b445721f
Author: Richard <legalize@xmission.com>
Date:   2014-10-11T22:19:07Z

    docs(guide/unit-testing): use whitespace to improve readability
    
    ☆.。.：・゜☆ Merci (◜௰◝) ☆.。.：・゜☆
    
    Closes #9572

commit 353de4f531ad05baab0dcd5b1de78b953f11cf6a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-12T16:55:37Z

    chore(docs): apply the anchorScroll offset feature to the docs app
    
    Closes #9360

commit 09c39d2ce687cdf0ac35dbb34a91f0d198c9d83a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-12T16:55:37Z

    feat($anchorScroll): support a configurable vertical scroll offset
    
    Add support for a configurable vertical scroll offset to `$anchorScroll`.
    
    The offset can be defined by a specific number of pixels, a callback function
    that returns the number of pixels on demand or a jqLite/JQuery wrapped DOM
    element whose height and position are used if it has fixed position.
    
    The offset algorithm takes into account items that are near the bottom of
    the page preventing over-zealous offset correction.
    
    Closes #9368
    Closes #2070
    Closes #9360

commit 0dd316efea209e5e5de3e456b4e6562f011a1294
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-12T16:52:44Z

    feat(jqLite): add private jqDocumentComplete function
    
    This helper function can be used to execute a callback only after the
    document has completed its loading, i.e. after the `load` event fires
    or immediately if the page has already loaded and
    `document.readyState === 'complete'`.

commit 20685ffe11036d4d604d13f0d792ca46497af4a1
Author: Rahul Doshi <rahuld223@yahoo.com>
Date:   2014-06-20T17:34:54Z

    feat(currencyFilter): add fractionSize as optional parameter
    
    currencyFilter accepts number of decimals to round off to
    
    Closes #3642
    Closes #3461
    Closes #3642
    Closes #7922

commit 9ba24c54d60e643b1450cc5cfa8f990bd524c130
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-10-10T19:10:20Z

    fix($http): allow empty json response
    
    When a response contains an `application/json` header and
    the response is empty the response should be left as is.
    
    Fixes #9532
    Closes #9562

commit 44746332fa89829cbaa28fcca806f99c8d81f5e8
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-10T12:49:36Z

    chore(CHANGELOG): add an extra new line after each item in the "BREAKING CHANGES" list
    
    This ensures that the next item will appear on a new line and be properly
    parsed as new list item (and not as the continuation of the current item),
    even if the current item does not end with a newline character.
    Currently, it would result is something like this:
    
        - **item 1**: due to ...
          blah1 blah1 blah1- **item 2**: due to...
          blah2 blah2 blah2
    
    instead of the intended:
    
        - **item 1**: duo to ...
          ...
        - **item 2**: due to ...
          ...

commit 9a2b6efd11b50a08bca3e475887369b654626cea
Author: Justin Walsh <justin@silvermoongroup.com>
Date:   2014-10-10T16:53:48Z

    docs(guide/Working With CSS): add doc for ng-isolate-scope

commit e83fab9568d6f91fdeb36619eaf6a4ad34527f2e
Author: Warlock <ddoronin@users.noreply.github.com>
Date:   2014-10-10T05:49:21Z

    docs(angular.extend): merge redundant sentences

commit 86a33613534715547ac5e2a5aec490e8b4fa3d55
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-10T05:16:16Z

    chore(CHANGELOG): remove duplicate breaking change for 1.3.0-rc.5

commit ea1897606f15442ee0d734dcdf4848130b6bbd4e
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-10T17:24:14Z

    docs(select): clarify policy of track by and select as

commit d71fb6f2713f1a636f6e9c25479870ee9941ad18
Author: Igor Minar <igor@angularjs.org>
Date:   2014-10-10T05:00:26Z

    fix(jqLite): remove native listener when all jqLite listeners were deregistered
    
    This fixes an iOS issue where some events buble only when native listeners are present (see #9509),
    but more importantly previously we would pass wrong argument into the `removeEventListenerFn`  which
    caused native listeners to be never deregistered. Oops!
    
    Closes #9509

commit addfff3c46311f59bdcd100351260006d457316f
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-09T23:48:56Z

    fix(select): add basic track by and select as support
    
    Instead of throwing an error when using "track by" and "select as" expressions,
    ngOptions will assume that the track by expression is valid, and will use it to
    compare values.
    
    Closes #6564

commit 6e4955a3086555d8ca30c29955faa213b39c6f27
Author: Matthew Miller <matthew.miller@alertmedia.com>
Date:   2014-10-09T18:43:36Z

    fix($http): don't run transformData on HEAD methods
    
    7b6c1d0 created this issue by using `Content-Type` to
    determine when to run `fromJson`.  Because `HEAD` methods do not contain
    a body but are supposed to return the `Content-Type` header that would
    have been returned if it was a `GET` this functionality fails.
    
    Closes #9528
    Closes #9529

commit 9db70d3959f8ff062a9e65029695f55c9c01de29
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-10T05:01:32Z

    test($route): fix typo in test description
    
    Closes #9541

commit b90f5e59cfb2a49814fc9caa241447e051d4a640
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-09T21:33:34Z

    docs(select): make more explicit that track by+select as will throw an error
    
    Closes #9503

commit 9e0ab14826994f1880b343034c081e040f1b9b59
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-09-28T22:56:42Z

    test(ngMock.$httpBackend): add tests for the existence of `when` shortcut methods
    
    Closes #9322

commit e499433f601463c55f9edfe9f70b7c4b464a0007
Author: James Kleeh <jjkleeh@ysu.edu>
Date:   2014-09-30T18:13:36Z

    docs($q): implement the same example for constructor as deferred
    
    The current documentation has a `return` in the middle of nowhere and somewhat complicates the example with unnecessary code. This implements the same code as in the example for the other way of using $q in order to simplify the differences between them.
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit bb390ef525b76be037d7a52c9acc186cc7b08b11
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-09T21:21:23Z

    chore(docs): update to dgeni-packaged 0.10.3
    
    Fixed dangling links to `#animations` fragments
    
    Closes #9367

commit aa99df9e53dfee1d5cee488a3afb318b9f93ac0b
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-10-01T11:56:48Z

    docs(*): fix dangling links
    
    Fix many dangling links

commit 2230fb4c1098b8c034cd43bdaa49f8f5747759c8
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-09-28T10:42:44Z

    test(ngRequired): add some tests for ngRequired
    
    Closes #9316

commit 01f50e1a7b2bff7070616494774ec493f8133204
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-09-28T08:02:50Z

    fix(formController): remove scope reference when form is destroyed
    
    Closes #9315

commit 9f2ad53084e08f477477b6d6b4e482c2cc87dd68
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-09-27T12:32:27Z

    docs(ngMock.$log): fix typos and links
    
    Closes #9313

commit c4e21efcb794711514ae029a54cfb0098c581067
Author: Hari Menon <imbleedingme@googlemail.com>
Date:   2014-09-24T20:30:01Z

    docs(tutorial): correct the summary to match the step's content
    
    Closes #9257

commit 5030707e760f2cba47ecad2ff72a9742cb413177
Author: Igor Minar <igor@angularjs.org>
Date:   2014-10-09T20:54:07Z

    refactor($compile): use createMap shortcut

commit 12ca1e38f9bbaf05801e171ea9d0b0cc3933b2bd
Author: Chris Inch <github@chrisinch.com>
Date:   2014-10-01T19:30:18Z

    docs(guide/compiler): add title to the page

commit 7b9fddfe771f854d3f527685796ce1286255d100
Author: skwakman <skwakman@xebia.com>
Date:   2014-09-25T08:06:14Z

    docs($compile): further clarify terminal parameter
    
    Clarifies that the terminal parameter will also exclude execution of any directives and expressions in the directive's own template.
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit a3f44ed1f09275a5765537da67105c6d2491e48a
Author: Ciro Nunes <ciroanunes@gmail.com>
Date:   2014-10-07T16:02:20Z

    docs(ngAria): correct wording and add resource

commit b0307a33ebb338405590345f281885cb6e17404d
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-10-08T06:58:02Z

    refactor($parse): remove dead code
    
    Closes #9489

commit 40d4bb58633f08d5e0d01819db7da765a9ea2f36
Author: Artem Chivchalov <chivchalov@gmail.com>
Date:   2014-09-23T08:32:48Z

    docs(ngRepeat): fix wrong paragraph order
    
    These paragraphes are related to `track by`, not to `as alias`.
    
    Closes #9226

commit 9c9959059eb84f0f1d748b70b50ec47b7d23d065
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-09-23T07:38:45Z

    fix($browser): do not decode cookies that do not appear encoded
    
    Closes #9211
    Closes #9225

commit ec8801794412dd5eacb923c72a823fda4c14bccd
Author: Justin Walsh <justin@silvermoongroup.com>
Date:   2014-10-09T16:10:21Z

    docs($compile): add 'templateNamespace' to example
    
    Closes #9522

commit da072d49a07b1d8e1f4dc54f24f9f34873ce4ad8
Author: Peter Coles <peter.m.coles@gmail.com>
Date:   2014-09-15T21:36:58Z

    docs($event): clarify $event is jQuery.Event
    
    The docs should state that an `$event` object is an instance of a jQuery.Event object. Whenever objects are passed around in a framework it's really helpful for the docs to state what’s inside the objects and how to expect them to be populated/work. I had to mess around in my console and with code to figure out what the `$event` object was.
    
    Closes #9102
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 4568bc037d3a71fcad00692d7f91f7aa89dbbc33
Author: Warlock <ddoronin@users.noreply.github.com>
Date:   2014-09-15T09:03:35Z

    docs: update angular.extend() documentation
    
    How to preserve original objects similar to jQuery.extend().
    
    Closes #9087

commit e07ebded23b2308175119214ed754cd563f0967a
Author: Igor Minar <igor@angularjs.org>
Date:   2014-10-09T19:00:20Z

    docs($http): use .get and .post shortcut methods in examples

commit 1f650bae4b07b074c0a732f029ccaafb622ffa32
Author: Guilherme de Souza <gui_souza@me.com>
Date:   2014-09-12T08:50:09Z

    docs(\$http): add POST request example
    
    Closes #9046

commit d1eec47cb8847adea19f48154a5da2d8be80b06f
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-09T15:03:20Z

    refactor($location): remove redundant spaces

commit a4db4e618779609003abe3957749732d02782561
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-10-09T15:02:11Z

    docs($location): fix description for `rewriteLinks`

commit aa1c23a2bfc50a22528fcf02abd6332f1e1a8dbc
Author: bolasblack <bolasblack@gmail.com>
Date:   2014-09-12T08:41:36Z

    docs(versions): remove the trailing slash in URLs when switch versions
    
    Because `https://docs.angularjs.org/api/` can handler the trailing slash,
    but `https://code.angularjs.org/1.2.24/docs/api` can not.
    
    Fix #9043
    Closes #9045

commit 58e8c02c14dbb18cc59743c0fb884da020009023
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-10-09T15:28:10Z

    docs(angular.injector): correct return type

commit 2435e2b8f84fde9495b8e9440a2b4f865b1ff541
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-10-03T23:13:52Z

    fix(select): manage select controller options correctly
    
    This fixes a regression that was introduced in 2bcd02d. Basically, the problem was that render() removed the wrong option from the select controller since it assumed that the option that was removed has the same label as the excessive option in existingOptions, but this is only correct if the option was popped from the end of the array. We now remember for each label whether it was added or removed (or removed at some point and then added at a different point) and report to the select controller only about options that were actually removed or added, ignoring any options that just moved.
    
    Closes #9418
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 944408edf8fa9fb7ea49f97a976770e13e1aa7b7
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-09T12:40:25Z

    chore(injectorSpec.js): make jshint happy
    
    ...oops ._.

commit 372fa6993b2b1b4848aa4be3c3e11f69244fca6f
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-09T11:49:49Z

    fix($injector): ensure $get method invoked with provider context
    
    0d3b69a5f27b41745b504c7ffd8d72653bac1f85 broke this by calling $get with an undefined
    context, which in strict mode would be undefined. This fixes this by ensuring that the
    provider is used as the context, as it was originally.
    
    Closes #9511
    Closes #9512

commit c7a9009e143299f0e45a85d715ff22fc676d3f93
Author: bullgare <bullgare@gmail.com>
Date:   2014-10-06T14:23:25Z

    fix($location): use clone of passed search() object
    
    Fixes bug when $location.search() is not returning search part of current url.
    
    Previously, the location's internal search object could be set by passing an object to the search()
    method. Subsequent changes to the passed search object would be exposed when requesting the search
    object, but those changes would not appear in the composed url.
    
    Now, the object is cloned, so the result of location.search() should match the contents of
    location.absUrl(), provided the object returned from location.search() is not changed.
    
    Closes #9445

commit daf37375d38bfa80c12d5e8b5b885c3b038e5622
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-08T22:32:00Z

    docs(select): fix formatting of and placement of selectAs/trackAs explanation

commit e6ece7d993c846889bf58cb384d759235e345450
Author: Brian Ford <btford@umich.edu>
Date:   2014-10-08T22:51:30Z

    docs(changelog): more release notes for 1.3.0-rc.5

commit 0563a0a636b1b586e3f31e2741cb27f9c4959b5b
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-09-11T22:59:34Z

    refactor(formController): remove redundant methods from nullFormCtrl

commit f4ff11b01e6a5f9a9eb25a38d327dfaadbd7c80c
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-10-08T22:05:54Z

    feat($route): ability to cancel $routeChangeStart event
    
    Calling `preventDefault()` on a `$routeChangeStart` event will
    prevent the route change and also call `preventDefault` on the `$locationChangeStart` event, which prevents the location change as well.
    
    BREAKING CHANGE:
    
    Order of events has changed.
    Previously: `$locationChangeStart` -> `$locationChangeSuccess`
      -> `$routeChangeStart` -> `$routeChangeSuccess`
    
    Now: `$locationChangeStart` -> `$routeChangeStart`
      -> `$locationChangeSuccess` ->  -> `$routeChangeSuccess`
    
    Fixes #5581
    Closes #5714
    Closes #9502
warning (4,100): Lines 2 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 0d3b69a5f27b41745b504c7ffd8d72653bac1f85
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-22T16:20:34Z

    fix($injector): throw when factory $get method does not return a value
    
    BREAKING CHANGE:
    
    Previously, not returning a value would fail silently, and an application trying to inject the
    value owuld inject an undefined value, quite possibly leading to a TypeError. Now, the application
    will fail entirely, and a reason will be given.
    
    Closes #4575
    Closes #9210

commit 39d0b36826a077f7549a70d0cf3edebe90a10aaa
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-10-08T11:36:33Z

    fix($animate): ensure hidden elements with ngShow/ngHide stay hidden during animations
    
    Prior to this fix if an element that contained ng-show or ng-hide was in its hidden state
    then any other animation run on the same element would cause the animation to appear despite
    the element itself already being hidden. This patch ensures that NO animations are visible
    even if the element is set as hidden.
    
    Closes #9103
    Closes #9493

commit 035ffb82c48b5ce2fbeda112f2eb8787d0626538
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-10-08T11:29:57Z

    chore($animate): enable temporary classes to be applied during an animation
    
    Closes #9493

commit d5445c601fafd6ecd38befeaa4c9ec7bb044127c
Author: Igor Minar <igor@angularjs.org>
Date:   2014-10-02T16:41:47Z

    fix($anchorScroll): don't scroll to top when initializing and location hash is empty
    
    Closes #8848
    Closes #9393

commit df1a00b11ac2722f4da441837795985f12682030
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-10-08T09:35:37Z

    fix($animate): permit class-based animations for leave operations if ngAnimateChildren is enabled
    
    Prior to this fix, $animate.leave placed a disabled animation on the element
    which prevented ngAnimateChildren from properly working. This patch now
    addresses that issue.
    
    Closes #8092
    Closes #9491

commit d9ff4e42ce1f59ea5af41a1300c4a433071d6e48
Author: Brian Ford <btford@umich.edu>
Date:   2014-10-06T22:43:54Z

    docs(changelog): release notes for 1.3.0-rc.5

commit b3e09be58960b913fee3869bf36e7de3305bbe00
Author: Sean Griffin <sean@thoughtbot.com>
Date:   2013-12-19T23:16:53Z

    feat($location): allow automatic rewriting of links to be disabled
    
    Currently, when the location provider is set to html5 mode, all links
    on the page are hijacked and automatically rewritten. While this may be
    desirable behavior in some cases (such as using ngRoute), not all cases
    where html5 mode are enabled imply the desire for this behavior.
    
    One example would be an application using the
    [ui-router](https://github.com/angular-ui/ui-router) library, with some
    pages that exist outside of angular. Links that are meant to go through
    the router use the `ui-sref` directive, so the rewrite behavior is
    unnecessary.
    
    Closes #5487

commit 0c2378de7928d07d545c6b10910799eb5997fae2
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-08T20:05:13Z

    refactor(ngAnimate): remove unneeded comparison
    
    It was supposed to be removed in 22358cf9c703d67f3cf9eb4899404b09578a5fad, but was not.

commit 30996f82afa03cd11771b3267e9367ecf9af6e6d
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-08T18:36:15Z

    fix(select): throw for selectAs and trackBy
    
    trackBy and selectAs have never worked together, and are fundamentally
    incompatible since model changes cannot deterministically be
    reflected back to the view. This change throws an error to help
    developers better understand this scenario.

commit aad60953ce1c68433b6ae74b6a62a55f80a45e6e
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-10-07T23:42:39Z

    refactor(select): reduce duplication and reorder functions

commit ab354cf04ef8277a87d1ea1e79f9d63876fa97c8
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-03T20:12:54Z

    fix(select): make ngOptions support selectAs and trackBy together
    
    This commit implements two functions, "isSelected()" and "getViewValue()"
    to properly compute an option's selected state and the model controller's
    viewValue respectively. These functions give proper precedence to "track by"
    and "select as" parts of the ngOptions comprehension expression, which were
    previously inconsistent and incompatible.
    
    Fixes #6564

commit 208114c2b2d5140f704325f9d4997d49f8a2b3fe
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-08T18:35:55Z

    chore(AngularPublic): remove `$$hasClass` from angular exports
    
    It was previously used for ngAnimate, but is no longer needed

commit 22358cf9c703d67f3cf9eb4899404b09578a5fad
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-08T18:34:26Z

    perf($animate): access DOM less in resolveElementClasses
    
    Previously we were reading DOM attributes frequently, now we can do it just once.

commit 003c44eceee54c3398b0d2971fd97a512d7f7cec
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-08T18:22:48Z

    perf($animate): don't join classes before it's necessary in resolveElementClasses
    
    In ngAnimate, we can't do this because the behaviour is exposed via the API. But
    in core, we can avoid a bit of work.

commit 9e4701a5ab9bbbf446e50e6e94e2c0f0ab5cdf39
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-08T18:18:22Z

    chore(ngAnimate): add TODO messages indicating desire to remove hack

commit cae01f49414868db8bd00e77a1c88dd8e075df81
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-08T02:42:59Z

    refactor($compile): use labaled variables to represent nodeType values
    
    This also does some cleanup in $animate

commit 667183a8c79d6ffce571a2be78c05dc76503b222
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-25T02:04:06Z

    fix(ngAnimate): defer DOM operations for changing classes to postDigest
    
    When ngAnimate is used, it will defer changes to classes until postDigest. Previously,
    AngularJS (when ngAnimate is not loaded) would always immediately perform these DOM
    operations.
    
    Now, even when the ngAnimate module is not used, if $rootScope is in the midst of a
    digest, class manipulation is deferred. This helps reduce jank in browsers such as
    IE11.
    
    BREAKING CHANGE:
    
    The $animate class API will always defer changes until the end of the next digest. This allows ngAnimate
    to coalesce class changes which occur over a short period of time into 1 or 2 DOM writes, rather than
    many. This prevents jank in browsers such as IE, and is generally a good thing.
    
    If you're finding that your classes are not being immediately applied, be sure to invoke $digest().
    
    Closes #8234
    Closes #9263
warning (13,100): Lines 11, 12 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 35049be9d9e1f6e6db56130dc71f395da459cb0d
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-30T17:42:51Z

    test(matchers.js): make toHaveClass matcher work better for SVG+jQuery

commit 323862ff63d22a18b5d195fec1fabe4a28e00078
Author: Izhaki <roey@gefri.org>
Date:   2014-10-07T22:34:44Z

    docs($compile): note template is ignored with element transclusion

commit e63f670ff2df331b1e7f3d2b0001034223719175
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-07-31T20:35:38Z

    docs(content): update Angular 1.2 mentions to Angular 1.3
    
    Angular 1.3 docs now describe the process of using this version instead of
    the older 1.2 that is the latest stable version.
    
    Also, update jQuery 1.10.x mentions to 2.1.x.

commit 6b786dcb578e0d12e9ea6c0498a9487ba1437a98
Author: Jesse Palmer <jesselpalmer@gmail.com>
Date:   2014-10-08T00:29:52Z

    docs(ngIf): update out-of-date link

commit 74a214c043ad8c38bb58d0daebc31b31b28ced32
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-10-08T02:52:19Z

    chore(ngScenario): make jshint happy
    
    Someone accidentally removed an important keyword which prevented a variable from being added to the global object
    
    Closes #9484
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit c93924ed275a62683b85c82f1c6c2e19d5662c9a
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-10-07T08:25:46Z

    fix($animate): ensure that class-based animations only consider the most recent DOM operations
    
    Prior to this fix $animate would maintain a count of each time a class was
    added and removed within $animate. With this fix, $animate instead only cares
    about the most recent addClass or removeClass operation and will only perform
    that operation (depending on what was last called).
    
    ```
    // before
    addClass    => +1
    removeClass => 0
    addClass    => +1
    addClass    => +2
    removeClass => +1
    // this will cause an addClass animation
    
    // now
    addClass    => add
    removeClass => remove
    addClass    => add
    addClass    => add
    removeClass => remove
    // this will cause a removeClass animation
    ```
    
    Closes #8946
    Closes #9458

commit a84480affb1d2714ebd4a03dd656a4bc516b8ceb
Author: Igor Minar <igor@angularjs.org>
Date:   2014-10-02T19:22:43Z

    refactor: use document.documentMode to determine msie version
    
    Closes #9398

commit 6fd36deed954b338e48390862971d465148dc1f2
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2013-07-18T16:59:31Z

    feat($location): add support for History API state handling
    
    Adds $location state method allowing to get/set a History API state via
    pushState & replaceState methods.
    
    Note that:
    - Angular treats states undefined and null as the same; trying to change
    one to the other without touching the URL won't do anything. This is necessary
    to prevent infinite digest loops when setting the URL to itself in IE<10 in
    the HTML5 hash fallback mode.
    - The state() method is not compatible with browsers not supporting
    the HTML5 History API, e.g. IE 9 or Android < 4.0.
    
    Closes #9027

commit ab240196bf5cdbe85a18bfd7e7a6a287bf5c22f7
Author: Ben Harold <benharold@mac.com>
Date:   2014-10-07T17:03:36Z

    docs($injector): fix syntax error
    
    There was a missing parenthesis in $injector test example
    
    Closes #9469

commit 613d0a3212de8dc01c817ca8526e09c57978a621
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-09-05T19:48:58Z

    fix($animate): abort class-based animations if the element is removed during digest
    
    Prior to this fix, if the element is removed before the digest kicks off then it leads
    to an error when a class based animation is run. This fix ensures that the animation will
    not run at all if the element does not have a parent element.
    
    Closes #8796

commit cb85cbcec1c876db6062a0dc0bad80f842782194
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-10-02T10:41:36Z

    fix($animate): clear the GCS cache even when no animation is detected
    
    $animate will cache subsequent calls to GCS in the event that the element
    with the same CSS classes and the same parentNode is being animated. Once the
    animation is started then $animate waits for one rAF before flushing the GCS
    lookup cache. Prior to this fix, if GCS was unable to detect any transitions
    or keyframes on the element then it would simply close the animation, but it
    would not trigger the rAF code to flush the cache. This issue caused a bug
    which made it difficult to detect why certain animations are not allowed to
    fire if the element didn't contain any CSS-based animations beforehand.
    
    Closes #8813

commit e843ae7a4cfb746760e1d8c3578d9ec613c3e2ee
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-08-29T15:02:18Z

    chore(IE8): remove all special code for IE8
    
    Remove all code that was IE8 specific
    
    Closes #8837

commit d9457aa288eb1536b9592cccc3aacd3c0955b130
Author: Casey Garland <caseyg1204@gmail.com>
Date:   2014-09-28T01:14:24Z

    docs(guide/index): fix broken link

commit 46db47bb37d6bf123efe79785896e28bb89383f7
Author: Jesse Palmer <jesselpalmer@gmail.com>
Date:   2014-10-02T00:56:17Z

    chore(publish.sh): fix url in script console output

commit 0e4390c9230708ba85569b754b674884b63ae9b9
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-10-06T22:15:05Z

    docs($injector): injectors aren't functions
    
    Closes #9453

commit c6d76d1e2e8768db6b367c95b3b3fa2972243aa7
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-10-06T20:47:49Z

    docs($injector): clean up docs for $injector#has
    
    Fixup return type and param info.
    
    Closes #9452

commit da366f7e926042b11cca7d86dddd84aa9acae8bf
Author: tommyangelo <tommyangelo1987@gmail.com>
Date:   2014-10-02T20:07:43Z

    docs(ngBindHtml): explain that angular-sanitize.js is needed to depend on ngSanitize
    
    Added comment. You need to include angular-sanitize.js otherwise you cant use ngSanitize!
    
    Closes #9400

commit 7911c3cfe77b014196549c81abc38a805d361af1
Author: Jesse Palmer <jesselpalmer@gmail.com>
Date:   2014-10-05T20:28:58Z

    docs(ngIf): wrap ngIf in code tags
    
    Closes #9435

commit 2cb0b309cbade898e2da351fb8500c4c154c132e
Author: erikrahm <erik@rahm.com>
Date:   2014-10-06T20:03:01Z

    docs(misc/faq): grammatical error fixes
    
    Merci beaucoup
    
    Closes #9451
    Closes #9450

commit 687981913c8500fe5dc718303fd6be7ffe4035b0
Author: Tim Kendrick <timkendrick@gmail.com>
Date:   2014-10-06T16:38:54Z

    chore(docs): remove unused gruntUtils import from docs config
    
    As of commit 11c5bb7, the gruntUtils import is no longer needed in the
    gitData docs config service.
    
    Closes #9446

commit 806ef998be1e89683a9ce9c1803fe002389533bf
Author: Bijan Boustani <bijanbwb@gmail.com>
Date:   2014-10-04T21:22:31Z

    docs(guide/introduction): fix grammar style
    
    Changed "you would currently have to write" to "you would otherwise have to write".
    
    Seems to make more sense this way since "currently" presupposes that someone new
    to Angular would be coming from a different paradigm, which they may or may not be.
    
    Closes #9428

commit a21d49c900c3a9c5af8eb243f08e4f78ebaa78a9
Author: Brian Ford <btford@umich.edu>
Date:   2014-10-01T23:01:32Z

    chore(npm): publish artifacts to npm
    
    Closes #2877

commit 43d4fffdbe7ad2aa5430c5e6219a039aacd41ab7
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-06T15:55:42Z

    chore(docs): update to dgeni 0.4.1 and dgeni-packages 0.10.1
    
    Adds a new processor to identify dangling links

commit 409ad62042a6340307aa335839ac43c69144203f
Author: Pete Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-06T15:38:01Z

    docs(CHANGELOG): remove reverted commit from 1.2.26
    
    See https://github.com/angular/angular.js/pull/9079#issuecomment-57954483

commit feba0174db0f8f929273beb8b90691734a9292e2
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-22T17:14:31Z

    fix($compile): remove comment nodes from templates before asserting single root node
    
    The compiler will no longer throw if a directive template contains comment nodes in addition to a
    single root node. If a template contains less than 2 nodes, the nodes are unaltered.
    
    BREAKING CHANGE:
    
    If a template contains directives within comment nodes, and there is more than a single node in the
    template, those comment nodes are removed. The impact of this breaking change is expected to be
    quite low.
    
    Closes #9212
    Closes #9215

commit 7b6c1d08aceba6704a40302f373400aed9ed0e0b
Author: Igor Minar <igor@angularjs.org>
Date:   2014-10-02T20:46:22Z

    fix($http): honor application/json response header and parse json primitives
    
    When server responds with Content-Type header set to application/json we now properly parse the response as JSON
    
    Closes #2973
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit f7174169f4f710d605f6a67f39f90a67a07d4cab
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-09-04T20:07:39Z

    fix(select): use $viewValue instead of $modelValue
    
    Closes #8929

commit f3539f3cb5d9477f50f065c6a0ac7d6ca0a31092
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-10-03T16:46:42Z

    fix($compile): use the correct namespace for transcluded svg elements
    
    This fixes the case when a directive that uses `templateUrl`
    is used somewhere in the children
    of a transcluding directive like `ng-repeat`.
    
    Fixes #9344
    Related to #8808
    Closes #9415

commit 607f016a0ba705ce40df0164360fb96a9d7f5912
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-02T21:27:52Z

    fix(orderBy): sort by identity if no predicate is given
    
    Closes #5847
    Closes #4579
    Closes #9403

commit f2942447c1ce88106951040a116f84006dccd987
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-02T17:09:45Z

    chore(release): create script to undo a release for given number

commit b8c5b87119a06edb8e8d1cefad81ee8d1f64f070
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-09-12T18:16:33Z

    fix($location): allow 0 in path() and hash()

commit 074a146d8b1ee7c93bf6d5892448a5c2a0143a28
Author: jimmywarting <jimmy@warting.se>
Date:   2014-10-01T15:18:20Z

    perf(ngBind): set textContent rather than using element.text()
    
    "Speeds up chrome with ~10% firefox by ~5%"
    
    We don't really see this result in benchmarks (https://www.dropbox.com/s/76wxqbvduade52s/big_table_benchmark_b1ee5396_vs_d580a954.zip?dl=0)
    However, it's basically harmless.
    
    Side effects:
    
    Use strict equality check for `undefined` to replace with empty string. Most target browsers will output `undefined` rather than the empty
    string if we don't do this. Previously, ngBindTemplate did not perform this check. However the change has been made to make behaviour
    consistent across all target browsers (chrome does output the empty string).
    
    Closes #9369
    Closes #9396
warning (5,100): Lines 3, 8, 9 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 86c7d1221c706993044583d51a0c61423fee5bcf
Author: Artem Tyurin <spacevillain@ya.ru>
Date:   2013-08-28T14:01:58Z

    fix(form): fix submit prevention
    
    Do not prevent submit when action
    attribute equals to an empty string.
    
    Closes #3370
    Closes #3776

commit 8da08a1ebd92468cb999b4842b53a4fb187e2403
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-02T16:45:36Z

    docs(CHANGELOG.md): update 1.2.26 release name

commit f7b2d85a2cd8f63be720e8c448046403183c5cb6
Author: Kent C. Dodds <kent@doddsfamily.us>
Date:   2014-10-02T15:40:45Z

    test($compile): add test for alternative syntax to get controllers from ancestors
    
    Because the regex that tests the `require` value will match more than just `^^?`,
    it is important to test other common ways to specify a controller requirement
    to ensure that a breaking change isn't introduced inadvertently. This adds a test
    for `?^^`.
    
    Closes #9389
    Closes #9390

commit 391d8c04da85347128bfd0a7d19f384d71f294e4
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-02T14:03:30Z

    docs($compile): improve transclusion documentation
    
    Closes #9352

commit 11c76369aade59f22cb9901977e6e771d63a01c7
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-10-02T12:13:32Z

    docs(guide/accessibility): add sortOrder to get it in the right position in the guide

commit dc5130c6110480da3c9fac48062877c472ea2bd5
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-02T06:05:36Z

    chore(docs): rearrange docs app search elements so close button is not first tab index

commit 84912134d5253be72079396099ab4322eb6b8f9a
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-10-02T04:05:48Z

    docs(changelog.md): update changelog for 1.3.0-rc.4 and 1.2.26

commit 59cb9e8a77629fcebbc959628c569179e389134f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-23T18:26:04Z

    chore(docs): show error 404 without partial failing
    
    We can move the test back into the main describe as it no longer causes an
    error message to be logged

commit 10644432ca9d5da69ce790a8d9e691640f333711
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-10-01T00:27:14Z

    fix(input): register builtin parsers/formatters before anyone else
    
    Previously, builtin parsers/formatters for e.g. `input[date]`
    or `input[number]` were added in the post linking phase to `ngModelController`,
    which in most cases was after a custom formatter/parser was registered.
    
    This commit registers builtin parsers/formatters already
    in the pre linking phase. With that builtin
    parsers run first, and builtin formatters run last.
    
    Closes #9218
    Closes #9358

commit 3624e3800fb3ccd2e9ea361a763e20131fd42c29
Author: Igor Minar <igor@angularjs.org>
Date:   2014-10-01T21:57:32Z

    fix(ngView): use animation promises ensure that only one leave animation occurs at a time
    
    the tracking depended on a local flag variable, which was susceptible to corruption due to
    race conditions.
    
    using promises ensures that the previousLeaveAnimation is nulled out only if it hasn't been
    canceled yet.
    
    Closes #9355
    Closes #7606
    Closes #9374

commit b1ee5386d584f208bce6d3b613afdb3bae9df76a
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-07-19T21:22:23Z

    perf(ngForm,ngModel): move initial addClass to the compile phase
    
    Closes #8268

commit ab80cd90661396dbb1c94c5f4dd2d11ee8f6b6af
Author: ltrillaud <ltrillaud@jouve.fr>
Date:   2014-09-08T09:03:28Z

    fix(compile): sanitize srcset attribute
    
    Applies similar sanitization as is applie to img[src] to img[srcset],
    while adapting to the different semantics and syntax of srcset.

commit 8199f4dbde65b5a0db78fa48327129625363c2a6
Author: Maxi Ferreira <charca@gmail.com>
Date:   2014-06-15T15:35:55Z

    docs(guide/forms): improve example
    
    When explaining ng-model-options, there's no print of `user.data` to show
    the difference between the default behaviour and updateOn: 'blur'

commit 313d7956e47cb514c720544e15353f30d3f1ff9f
Author: Brian Feister <brian@drm.st>
Date:   2014-09-30T17:38:10Z

    docs(minerr/unpr): note that ctrls cant depend on other ctrls

commit b9479ee73b6e7a93b2947ab43ad095557db46247
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-09-17T17:43:49Z

    chore(ngCsp): add e2e tests
    
    Also changes `connect:devserver` and `connect:testserver` to conditionally serve files with csp headers when the path contains `.csp` somewhere.
    
    Closes #9136
    Closes #9059
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 769a00dc867679d6e206d6fa74809efcd7e6ba34
Author: active-low <gregjhogan@gmail.com>
Date:   2014-09-29T01:02:38Z

    docs(guide/concepts): improve readability

commit 6593c2371ec3afa2a153aab092b027b40b1d42b1
Author: Adam Humphrey <adzample@gmail.com>
Date:   2014-09-24T02:55:37Z

    docs(readme): fix formatting

commit 8b54524c0704b33409ff6827e5f8830e046c4204
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-09-30T00:10:16Z

    docs($compile): fix a broken link

commit 66bb5aa41c45eab94848d421775ba6704b0bd500
Author: Justin Walsh <justin@silvermoongroup.com>
Date:   2014-09-30T07:32:19Z

    docs(guide/compiler): change span to block element in draggable example
    
    The draggable example does not work as expected in Chrome (37.0.2062.124 m).
    The span disappears when dragged beyond what appears to be a small area.
    Changing the span to a block element (with a width of 65px) resolves this issue.
    An alternative solution would be to change the span to a div.

commit b186709003954cb53d25d3371fed85480a0d5e2f
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-09-29T23:55:34Z

    docs($compile): add header to example

commit a27d827c22b0b6b3ba6b7495cf4fc338c6934b37
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-30T14:22:16Z

    fix($compile): get $$observe listeners array as own property
    
    Prevent accidentally treating a builtin function from Object.prototype as the binding object, and thus
    preventing the compiler from throwing when using attribute binding names which match a property of the
    Object prototype.
    
    Closes #9343
    Closes #9345
warning (3,100): Lines 1, 2 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 2bcd02dc1a6b28b357d47c83be3bed5c9a38417c
Author: Brian Ford <btford@umich.edu>
Date:   2014-09-24T22:33:35Z

    fix(select): make ctrl.hasOption method consistent
    
    Prior to this fix, options added to a select by ngOptions would not cause
    `selectCtrl.hasOption` to return `true`
    
    Closes #8761

commit b0033a44bdc674aba6795f0e0454e07e594d90c2
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-29T20:56:22Z

    chore(npm-shrinkwrap): update to dgeni-packages 0.10.0

commit 76b755f3cb8e7d0d453d5f2ca3eaf2f2cdf82d1f
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-09-26T20:20:24Z

    chore(e2e): bump protractor to version 1.3.1

commit cd2cfafcab0e24386a5cb9e5cc6f7a6e8d79b31b
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-09-14T16:47:37Z

    refactor($scope): prevent multiple calls to listener on `$destroy`
    
    Prevent isolated scopes from having listeners that get called
    multiple times when on `$destroy`

commit eb935e6be0650ace948c3e51b1acea243629660d
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-09-28T23:04:10Z

    test($http): fix typo in spec name
    
    'applyAapply' -> 'applyAsync'.
    
    Closes #9323

commit 5572b40b15ed06969c8e0e92866c5afd088484b4
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-09-13T18:51:30Z

    refactor($parse): change 'this' to a $parse keyword instead of scope field
    
    BREAKING CHANGE:
    - $scope['this'] no longer exits on the $scope object
    - $parse-ed expressions no longer allow chaining 'this' such as this['this'] or $parent['this']
    - 'this' in $parse-ed expressions can no longer be overriden, if a variable named 'this' is put on the scope it must be accessed using this['this']
    
    Closes #9105
warning (6,100): Lines 4 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 4a6c7cf8cee28864531b75dfa8d651259be16f99
Author: Brian Iversen <biversen21@gmail.com>
Date:   2014-09-26T16:51:58Z

    docs(guide): update compiler guide with minor grammatical fixes
    
    Minor changes to grammar. Changed sentence "But the declarative language
    is also limited, since it does not allow you to teach the browser new syntax."
    to now read "However, the declarative language is also limited, as it does not
    allow you to teach the browser new syntax."
    However is a less informal start to a sentence, and replacing "since"
    correctly references extent/degree rather than comparison of time.

commit 27d12340d9054342b5f705085940d0aaf4d3e867
Author: Victor Queiroz <victorcqueirozg@gmail.com>
Date:   2014-09-26T21:37:07Z

    docs(guide): update directive guide to not imply ngView is part of core

commit fb0c77f0b66ed757a56af13f81b943419fdcbd7f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-25T21:27:16Z

    fix($compile): connect transclude scopes to their containing scope to prevent memory leaks
    
    Transcluded scopes are now connected to the scope in which they are created
    via their `$parent` property. This means that they will be automatically destroyed
    when their "containing" scope is destroyed, without having to resort to listening
    for a `$destroy` event on various DOM elements or other scopes.
    
    Previously, transclude scope not only inherited prototypically from the scope from
    which they were transcluded but they were also still owned by that "outer" scope.
    This meant that there were scenarios where the "real" container scope/element was
    destroyed but the transclude scope was not, leading to memory leaks.
    
    The original strategy for dealing with this was to attach a `$destroy` event handler
    to the DOM elements in the transcluded content, so that if the elements were removed
    from the DOM then their associated transcluded scope would be destroyed.
    
    This didn't work for transclude contents that didn't contain any elements - most
    importantly in the case of the transclude content containing an element transclude
    directive at its root, since the compiler swaps out this element for a comment
    before a destroy handler could be attached.
    
    BREAKING CHANGE:
    
    `$transclude` functions no longer attach `$destroy` event handlers to the
    transcluded content, and so the associated transclude scope will not automatically
    be destroyed if you remove a transcluded element from the DOM using direct DOM
    manipulation such as the jquery `remove()` method.
    
    If you want to explicitly remove DOM elements inside your directive that have
    been compiled, and so potentially contain child (and transcluded) scopes, then
    it is your responsibility to get hold of the scope and destroy it at the same time.
    
    The suggested approach is to create a new child scope of your own around any DOM
    elements that you wish to manipulate in this way and destroy those scopes if you
    remove their contents - any child scopes will then be destroyed and cleaned up
    automatically.
    
    Note that all the built-in directives that manipulate the DOM (ngIf, ngRepeat,
    ngSwitch, etc) already follow this best practice, so if you only use these for
    manipulating the DOM then you do not have to worry about this change.
    
    Closes #9095
    Closes #9281

commit 6417a3e9eb7ab0011cefada8db855aa929a64ff8
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-25T20:06:07Z

    feat(Scope): allow the parent of a new scope to be specified on creation
    
    This enables us to place transclude scopes more accurately in the scope hierarchy.

commit 07e3abc7dda872adc3fb25cb3e133f86f494b35d
Author: Caitlin Potter <snowball@defpixel.com>
Date:   2013-10-20T07:28:25Z

    feat($compile): optionally get controllers from ancestors only
    
    Implement option to strengthen require '^' operator, by adding another '^'.
    
    When a second '^' is used, the controller will only search parent nodes for the
    matching controller, and will throw or return null if not found, depending on
    whether or not the requirement is optional.
    
    Closes #4518
    Closes #4540
    Closes #8240
    Closes #8511

commit b9df1216557ec3355ef6afc6c343d29e4c630d49
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-26T19:51:55Z

    chore(docs): fix links to github
    
    Closes https://github.com/angular/code.angularjs.org/issues/13

commit b5bb4a986a45f139f0130a7a4f5a3e3a397d92cf
Author: Brian Ford <btford@umich.edu>
Date:   2014-09-19T00:08:28Z

    docs(guide/accessibility): explain ngAria

commit 2c8b4648526acf5c2645de8408a6d9ace2144b5f
Author: Leonardo Zizzamia <leonardo.zizzamia@gmail.com>
Date:   2014-09-13T22:39:16Z

    perf(benchmark): add ngBindOnce benchmarks to largetable-bp

commit a192c41ddc457050b7ec17775c9965cffa40507e
Author: Sandeep Panda <sandeep.panda92@gmail.com>
Date:   2014-09-26T07:56:18Z

    docs(guide/index): add book AngularJS: Novice to Ninja
    
    I wrote a book on AngularJS (AngularJS: Novice to Ninja).
    
    Closes #9293

commit a8fe2cc345c4e28043a0cd0e332028698f6dfe0b
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-09-20T18:41:34Z

    test(input): test that number validates with unspecified viewValue
    
    Adds an additional test verifying that a number which is not required will validate successfully
    when ngModelCtrl.$validate() is called. Before 92f05e5 landed, this would have failed because of
    a parse error.
    
    Closes #9193

commit e522c25fd4927e32d1d304d8ac4f77f4b03ab77c
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-24T16:22:11Z

    chore(docs): remove unused code

commit 5dbc2d65f381bc7be5c671e1e73862b2deafc7e8
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-24T14:01:38Z

    chore(docs): improve logo rendering performance

commit 27300072d179339bcd1a0bbb1cd2bcdcf9f8dec4
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-24T14:01:20Z

    chore(protractor): annotate $animate to allow tests to run under strict-di

commit 7ffc247d0fdd80ca4a01c75a257b038e38a28926
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-24T14:01:20Z

    chore(docs): minify javascript

commit 8ab673d430c5895702ca9fdf99dba5327e65d04f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-24T08:51:10Z

    chore(docs): ensure DI annotations are in place

commit b9e899c8b2dd3720f5d333cebcbcd29a0152e793
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-24T22:04:03Z

    test(ngModel): rename test to better reflect what is being tested
    
    I meant to do this in before 92f05e5a5900713301e64373d7b7daa45a88278b landed, sorry u_u

commit 92f05e5a5900713301e64373d7b7daa45a88278b
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-24T21:20:50Z

    fix(ngModel): do not parse undefined viewValue when validating
    
    Previously, if a viewValue had not yet been set on the element, it could incorrectly produce a
    parse error.
    
    This change prevents the parsers from running if a view value has not yet been committed.
    
    Closes #9106
    Closes #9260

commit e81ae1464dd1d12080c89ed6c7567395ed712f9a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-23T18:26:04Z

    chore(docs): show error 404 without partial failing
    
    We can move the test back into the main describe as it no longer causes an
    error message to be logged

commit de38899f747f3883eccc79c167a1124670fe3201
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-09-24T01:47:24Z

    docs(changelog): add release notes for 1.3.0-rc.3

commit 729c238e19ab27deff01448d79342ea53721bfed
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-23T14:30:03Z

    feat(input): support dynamic element validation
    
    Interpolates the form and form control attribute name, so that dynamic form controls (such as those
    rendered in an ngRepeat) will always have their expected interpolated name.
    
    The control will be present in its parent form controller with the interpolated property name, and
    this name can change when the interpolated value changes.
    
    Closes #4791
    Closes #1404

commit ace40d552603d2d44582bf794a76fc44f515713f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-23T17:43:08Z

    chore(docs): refactor the docs app search for better bootup time
    
    This commit refactors how the search index is built. The docsSearch service
    is now defined by a provider, which returns a different implementation of
    the service depending upon whether the current browser supports WebWorkers
    or now.
    
    * **WebWorker supported**: The index is then built and stored in a new worker.
    The service posts and receives messages to and from this worker to make
    queries on the search index.
    
    * **WebWorker no supported**: The index is built locally but with a 500ms
    delay so that the initial page can render before the browser is blocked as
    the index is built.
    
    Also the way that the current app is identified has been modified so we can
    slim down the js data files (pages-data.js) to again improve startup time.
    
    Closes #9204
    Closes #9203

commit fd8997551f9ed4431f5e99d61f637139485076b9
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-09-12T12:17:32Z

    feat(formController): add $setUntouched to propagate untouched state
    
    Closes #9050

commit d8c8b2ebb727b81eef44d8845ca9393ea3099ee1
Author: Brian Ford <btford@umich.edu>
Date:   2014-09-22T22:27:00Z

    chore(bower): add ngAria module to script

commit f5bb34ab4ab4b531076704333a64616723cb6f49
Author: Andrew Delikat <andrewdelikat@gmail.com>
Date:   2014-07-03T21:00:34Z

    docs(tutorial/step_05): fix typo

commit 4b83f6ca2c15bd65fe2b3894a02c04f9967fbff4
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-09-01T19:25:43Z

    fix(ngModel): support milliseconds in time and datetime
    
    Closes #8874

commit a591e8b8d302efefd67bf0d5c4bad300a5f3aded
Author: Rouven Weßling <me@rouvenwessling.de>
Date:   2014-09-04T21:51:02Z

    perf(map): use Array.prototype.map
    
    Replace helper functions with the native ES5 method

commit 6b05105c085e59a8963dcdb1166c9193315725f8
Author: William Chen <willchen90@gmail.com>
Date:   2014-09-19T04:53:51Z

    docs(triaging): fix formatting

commit 728832ec857a8caa1e47adc9880c883cb74612e4
Author: Bocharsky Victor <bocharsky.bw@gmail.com>
Date:   2014-09-22T11:52:07Z

    docs(guide/$location): fix broken link

commit f1a75a445c500ac25980b8cfd51d9f9c81e613b1
Author: Christopher Rains <crains@sonusgeneration.com>
Date:   2014-09-19T19:32:17Z

    docs(tutorial/step_02): fix formatting

commit c59bee5d21a6c409ea9583f92abeb2c3fa825661
Author: James Ferguson <jamesanthonyferguson@gmail.com>
Date:   2014-09-19T04:10:21Z

    docs(readme): improve readability

commit 17ecf84b90d4ba0a7f0f9343bfce9cd130c5bd10
Author: Maarten Stolte <maarten.stolte@gmail.com>
Date:   2014-09-20T04:56:04Z

    docs(ngAria): fix wording

commit df8d9507aaf8882b87117c9117b17119e6a9d738
Author: Ariel Mashraki <ariel@codeoasis.com>
Date:   2014-09-21T11:55:40Z

    docs(route): remove irrelevant note
    
    Closes #9196
    Closes #9200

commit 6e7fbe77c9812e395c9039774084cf5cf8a05281
Author: krusty <krusty.ar@gmail.com>
Date:   2014-09-22T00:48:04Z

    docs(guide/directive): remove note about default `restrict` value
    
    The text said a directive wouldn't work out of the box as an element, but the note immediatelly
    below says that by default the directives restrict to elements or attributes.
    
    11f5aee made the removed comments invalid.
    
    Closes #9205

commit 3686f45398ddd45e7a155f825821664cabaf9e16
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-09-19T23:42:43Z

    chore($http): disable flaky JSONP test
    
    See #9185

commit ad28baaa6ccf152930d9a4a7c85056e607d6242d
Author: Brian Ford <btford@umich.edu>
Date:   2014-09-19T17:13:44Z

    refactor(ngAria): bind to ngModel rather than form types

commit 8f9c4daca5e40bf91492c1c897bad4f8804ddeb1
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-19T21:53:48Z

    docs(limitTo): restore the missing * to make comment a jsdoc block

commit f0c94ea292d214c873eaa82a901ca5c2abc26f66
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-19T21:45:14Z

    docs(limitTo): exclude the e2e test that fails on safari
    
    Safari and doesn't like the minus key to be sent to it via Protractor.
    Commenting out rather than using xit so that it passes the build!

commit 729129b461f5175c7650599d528f4f58a5544aec
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-19T21:42:48Z

    docs(limitTo): exclude the e2e test that fails on safari
    
    Safari and doesn't like the minus key to be sent to it via Protractor.
    Commenting out rather than using xit so that it passes the build!

commit bf2c55ea297cc55786593dd4100468b7103df0ca
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-19T21:36:15Z

    docs($aria): add basic missing docs for the $aria service
    
    The individual service methods should be documented too.
    
    cc: @arbus

commit deafb5e5459fce863d9254bfe621df18dd457648
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-19T21:35:51Z

    docs(limitTo): exclude the e2e test that fails on safari
    
    Safari and doesn't like the minus key to be sent to it via Protractor.

commit 0702aef7eedf2d86a00ffc11a1f02c21a8968e30
Author: Ciro Nunes <ciroanunes@gmail.com>
Date:   2014-09-11T17:11:24Z

    docs(guide/unit-testing): clarify the use of underscore notation
    
    Closes #9024

commit f0ee3353112fd84a48cf3214174536ab19e5823d
Author: Ciro Nunes <ciroanunes@gmail.com>
Date:   2014-09-10T17:56:18Z

    test(injector): allow service names with a single underscore
    
    Closes #9024

commit 25d0eff3e6bbed32aa772f126fbd8392eb2faa50
Author: Zahid Mahir <zahid@zmhr.me>
Date:   2014-09-09T15:35:04Z

    docs(tutorial/step-3): correct slight grammar issue
    
    Closes #8996

commit bd41bd594cb9646c5090c54de0bbb144ac3e46b5
Author: jimmywarting <jimmy@warting.se>
Date:   2014-09-09T10:41:25Z

    docs(limitTo): fix input type in examples
    
    Closes #8989

commit 373d7c95d9042123204c07c74be5815b2fc09318
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-09-13T20:33:15Z

    docs(ngResource): fix error in one of the code examples
    
    Closes #8948
    Closes #9069

commit 4c5c762378c77a56978815570211d28389dcd098
Author: Sercan Eraslan <info@sercaneraslan.com>
Date:   2014-09-04T07:54:00Z

    docs(navigation): side navigation footer overlap problem fix
    
    Closes #8923

commit d1434c999a66c6bb915ee1a8b091e497d288d940
Author: Subra <subra@orangebrush.net>
Date:   2014-07-25T17:15:19Z

    feat(ngAria): add an ngAria module to make a11y easier
    
    Conditionally adds various aria attributes to the built in directives.
    This module currently hooks into ng-show/hide, input, textarea and
    button as a basic level of support for a11y.
    
    Closes #5486 and #1600

commit 8b8f6f512446abbd986cb5a0da3adbc494988115
Author: Luke Schoen <ltfschoen@users.noreply.github.com>
Date:   2014-09-15T11:45:31Z

    docs(guide/directive): fix grammar

commit 25082b3439580071e8c593af621bf202b3691f9e
Author: Matt Kim <github@mattkim.com>
Date:   2014-09-16T07:39:34Z

    docs(misc/faq): fix typo

commit 27b3ea4d3240962a7e85fd93f378bba4784f338d
Author: Greg Fedirko <doublelift@users.noreply.github.com>
Date:   2014-09-18T18:57:39Z

    docs(guide/$location): improve readability

commit ffc32b4e42754906e5dd29ec3841df3f8406956c
Author: DeK <nofatclips@gmail.com>
Date:   2014-09-18T07:37:23Z

    docs(guide/migration): fix typo

commit 80b0909927f3e8ef3c0c183c8f3ccdeb23074ffb
Author: Luke Schoen <ltfschoen@users.noreply.github.com>
Date:   2014-09-17T01:07:06Z

    docs(tutorial): improve readability

commit efbb365533346837a7950ea016429560bd83b6d3
Author: Christopher Rains <crains@sonusgeneration.com>
Date:   2014-09-18T17:14:43Z

    docs(tutorial): fix formatting
    
    - proper case "jQuery" vs "JQuery"
    - wrap ng-view in markdown code `ng-view`

commit 38e0ab9bd884812a6e37474cd4dadf7b75e77cb1
Author: Brian <tangerinewhite32@gmail.com>
Date:   2014-09-16T19:47:09Z

    docs(guide/filter): fix label in example

commit 3c53b28cc20689271f6a97a4a23af2c7b2d95330
Author: jeffavis <jeffavis@gmail.com>
Date:   2014-09-17T17:46:17Z

    docs(guide/bootstrap): fix missing ngController in example

commit 0ba864184b5b6b6c81621b2b270239bb32b8c02a
Author: Rahul Doshi <rahuld223@yahoo.com>
Date:   2014-09-18T21:54:58Z

    docs(guide): add angular-localization module to internationalization section
    
    Closes #9158

commit 4f9dc44f88d61609837b30696ecb286aa43af0a9
Author: Sebastian Müller <info@sebastian-mueller.net>
Date:   2014-09-18T18:19:15Z

    refactor(ngMessages): remove unused $scope
    
    Closes #9150

commit f7a4a70c28daa19239a4350eac3092cab73aa666
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-17T18:11:08Z

    chore(npm-shrinkwrap): update to dgeni-packages v0.10.0-rc.6
    
    Closes https://github.com/angular/dgeni-packages/pull/70

commit 8428a0adeff0d23feea6446e4bd284b5daa14a12
Author: Jose Martinez <jose.a.martinez@gmail.com>
Date:   2014-09-16T12:54:46Z

    docs(error/$controller/noscp): fix example
    
    Fix the "correct" example to have the proper syntax for creating the locals
    object and provide a more explicit explanation as to how the scope object
    should be provided.

commit 14a92a5982bc516ab7fffe3e170bc33c6efc7308
Author: Brian Ford <btford@umich.edu>
Date:   2014-09-16T21:52:06Z

    docs(changelog): release notes for 1.2.25

commit 798ed3be213275d22d014b3b57c6c6aff5430c13
Author: Brian Ford <btford@umich.edu>
Date:   2014-09-16T21:28:54Z

    docs(changelog): release notes for 1.3.0-rc.2

commit 46274102454038ee7fd4543a32166e9bbbc98904
Author: Brian Ford <btford@umich.edu>
Date:   2014-09-11T22:32:45Z

    fix(select): update option labels when model changes
    
    Closes #9025

commit 7c6026437afe2ea4bdf824cbe022d4849264bb70
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-16T12:12:24Z

    docs(guide/filters): add a note about $stateful flag and stateful filters

commit 76741a9393160b2f247c14a1e592badd12d4e061
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-14T20:40:53Z

    refactor($parse): merge ternary and ternaryFn methods
    
    splitting the code into two chunks doesn't buy us anything and only makes the code harder to follow

commit 8900390add1400ad49173416247d7312628f3013
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-15T20:40:16Z

    refactor($parse): name anonymous fns for easier debugging and profiling

commit fca6be71274e537c7df86ae9e27a3bd1597e9ffa
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-09-10T05:03:10Z

    perf($parse): execute watched expressions only when the inputs change
    
    With this change, expressions like "firstName + ' ' + lastName | uppercase"
    will be analyzed and only the inputs for the expression will be watched
    (in this case "firstName" and "lastName"). Only when at least one of the inputs
    change, the expression will be evaluated.
    
    This change speeds up simple expressions like `firstName | noop` by ~15%
    and more complex expressions like `startDate | date` by ~2500%.
    
    BREAKING CHANGE: all filters are assumed to be stateless functions
    
    Previously it was a good practice to make all filters stateless, but now
    it's a requirement in order for the model change-observation to pick up
    all changes.
    
    If an existing filter is statefull, it can be flagged as such but keep in
    mind that this will result in a significant performance-penalty (or rather
    lost opportunity to benefit from a major perf improvement) that will
    affect the $digest duration.
    
    To flag a filter as stateful do the following:
    
    myApp.filter('myFilter', function() {
      function myFilter(input) { ... };
      myFilter.$stateful = true;
      return myFilter;
    });
    
    Closes #9006
    Closes #9082

commit ec9c0d76fe7af2561fb0f5c4396a7d3edad2f2ce
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-14T21:00:42Z

    chore(largetable-bp): fix typo in main.html

commit fd2d6c02f9654e753d3655a3377a9534f7a54de3
Author: Stephen Bunch <bunchclone@gmail.com>
Date:   2014-08-19T15:00:17Z

    feat(ngInclude): add template url parameter to events
    
    The 'src` (i.e. the url of the template to load) is now provided to the
    `$includeContentRequested`, `$includeContentLoaded` and `$includeContentError`
    events.
    
    Closes #8453
    Closes #8454

commit cfdd16157eaac0e29d83d7ce38ec7adcb172621b
Author: Georgii <thorn.mailbox@gmail.com>
Date:   2014-09-15T18:25:29Z

    docs(ngModelOptions): mention that it's inherited
    
    Closes #9096
    Closes #7212

commit 06280a14b4edaf730966e1169639a22e7428a152
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-15T16:09:37Z

    docs(ngView): remove obsolete comment from code sample
    
    Closes #9086

commit 8173382c4ba1adb3646be52923b0839b4cf7c1f4
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-15T13:57:07Z

    chore(docs): remove excess indentation from code blocks
    
    dgeni-packages 0.10.0-rc.5 has a fix for this problem, so this commit updates
    to that version.
    Adds a new e2e test to prove this is fixed.
    
    Closes #8963

commit 55244390c805ce95c967fa75759a971c2cd0ce09
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-15T13:55:42Z

    test(docs): fix url matching on api e2e tests

commit fb7e05cc38e5030edf32cf673acdd879f69eed28
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-15T13:55:18Z

    chore(docs): ensure all docs e2e tests are run

commit ea94e63e35a9313a5d918dc37394d2bad6c4204c
Author: Melissa Ip <nokami.hybrids@gmail.com>
Date:   2014-09-14T19:43:42Z

    docs(ngShowHide): use backticks to denote CSS classes and directive names
    
    add backticks around directive names to improve documentation consistency, as it's used in some
    parts of the docs already.
    
    Closes #9081

commit 30354c58fe2bd371df364f7a3f55b270692a4051
Author: Michael Benford <michael@michaelbenford.net>
Date:   2013-11-08T02:38:04Z

    fix(jqLite): fix event.stopImmediatePropagation() so it works as expected
    
    jqLite doesn't override the default implementation of event.stopImmediatePropagation()
    and so it doesn't work as expected, i.e, it doesn't prevent the rest of the event
    handlers from being executed.
    
    Closes #4833

commit 19871d28cfcd587dec6594c008ca742db8cb56a5
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-12T22:04:35Z

    test(docs): add extra docs e2e tests

commit 63761fdac1980f0eb8fc1599bfc1d358ff199200
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-12T22:04:35Z

    test(docs): improve docs e2e tests

commit 3d367eb7b906ec1e9bee2c97d8e79a31301be62b
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-12T22:04:35Z

    chore(docs): update to dgeni-0.4.0
    
    * update package with new services and computeId config
    * generateIndexPagesProcessor was not using log
    * use StringMap not ES6-shim Map in errorNamespaceMap
    * remove unused dependencies from generateErrorDocsProcessor
    * ensure generatePagesDataProcessor adds its doc to the collection
    * debugDumpProcessor was moved to dgeni-packages

commit d13b4bd1f5f2abaad00f5d1bf81f79549a8d0e46
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-12T12:25:41Z

    fix($parse): ensure CSP assignable expressions have `assign()`
    
    Fixes regression where the `assign()` method was not added to chains of identifiers in CSP mode,
    introduced originally in b3b476d.
    
    Also fixes the $parse test suite to ensure that CSP code paths are taken when they're expected to be
    taken.
    
    Closes #9048

commit c1f2c3ea83f578dd65005e235aa58799de8e7646
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-12T14:08:24Z

    refactor($parse): remove commented out code

commit 6af2ff2c7d6dfef07f477ab2649ab610ea82b2aa
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-12T14:06:12Z

    refactor($parse): clean up object literal fn
    
    No measurable impact on performance

commit 5cf1d89692b58f652b3186dc2a09c7affe443e75
Author: Georgii <thorn.mailbox@gmail.com>
Date:   2014-09-11T13:33:29Z

    refactor(ngEventDirs): remove a useless call
    
    The event names are already lower-case.

commit 58adaa66346eeaf54cab5d7de9936e17aadb0d4c
Author: Georgios Kalpakas <g.kalpakas@hotmail.com>
Date:   2014-09-11T19:12:27Z

    docs(CHANGELOG.md): fix typos for ng-switch-changed workaround
    
    Fix the JavaScript errors in the work-around proposed in 0f806d9 in order to emulate the behaviour
    of the removed `change` attribute of ngSwitch.
    
    Closes #9034

commit 0eadee5c24ebc856f773a75184a82fd315f6915b
Author: Justin Walsh <justin@silvermoongroup.com>
Date:   2014-09-10T13:37:33Z

    docs(guide/forms): correct grammar

commit bd8a9127749def7933e2df2005e5620288c8089b
Author: SirTophamHatt <mjduggan24@gmail.com>
Date:   2014-09-10T20:39:35Z

    docs(guide/providers): note that services can create functions
    
    The conclusion table incorrectly states that services can not create functions.
    New table row added to separate "can create functions" and "can create primitives".

commit a3962f0df3f9b8382b47952f9e4fcb48a4cc098b
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-10T11:20:31Z

    fix(ngResource): make badcfg error message more helpful
    
    The error message should help identify the problem. To do so, more details need to be provided.
    
    Closes #9005
    Closes #9010

commit eb4afd45f77d7d67744e01ce63a831c13c2b22e8
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-09-05T22:53:22Z

    fix(i18n): fix typo at i18n generation code
    
    Fix typo at i18n generation code. This would remove the
    property `macFrac` that has no meaning from all the
    generated locales

commit 1c8a7459c90efc77b1a0987f976e3bddab4565fe
Author: Reuben Doetsch <reuben.doetsch@gmail.com>
Date:   2014-09-05T12:32:54Z

    feat(limitTo): support numeric input to limitTo
    
    Closes #8926

commit 9cd272ac60eeac305e208a0712d9c03a666ec076
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-10T21:52:32Z

    docs(tutorial/steps-11&12): add warning about bower conflict error
    
    See: https://github.com/angular/angular-phonecat/issues/163#issuecomment-55181854

commit 1a1ef62903c8fdf4ceb81277d966a8eff67f0a96
Author: Brian Ford <btford@umich.edu>
Date:   2014-08-29T20:44:08Z

    fix(ngModel): do not reset bound date objects
    
    Previously, if you bound a `Date` object to `<input type="time">`,
    whenever you changed the time, the day, month, and year fields of
    the new resulting bound `Date` object would be reset. Now fields
    not modified by bound time input elements are copied to the new
    resulting object.
    
    Same for input types of `month`, `week`, etc.
    
    Closes #6666

commit 3e51b84bc19f7e6acc61cb536ddcdbfed307c831
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-09-10T18:00:50Z

    fix(input): always pass in the model value to `ctrl.$isEmpty`
    
    Fixes #5164
    Closes #9017

commit a0d6e648893d212aec922c3b80d26d568d76b0e3
Author: Michael Silver <rush340@users.noreply.github.com>
Date:   2014-08-21T20:46:32Z

    docs(tutorial): update step 7 to reference angular-phonecat
    
    This changes the example JSON to be the actual bower.json for angular-phonecat,
    with name set to angular-phonecat.

commit 1d36cff22e5bf7464805c8761289b14d7e301da3
Author: standup75 <me@standupweb.net>
Date:   2014-08-22T13:18:39Z

    docs(ngResource): document steps to skip default json serialization/deserialization

commit 56f09f0b44048b62f964d29db4d3d2630662f6ea
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-08-15T04:11:33Z

    perf($compile): move $$isolateBinding creation to directive factory instead of on each link

commit 14183833f9106a3ab4c7621bcf964fc2b5cc96e6
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-10T17:53:15Z

    docs(angular.getTestability): unpublish the function as it is not public

commit d307e77ff3a3c4170011fe88dbf562a69a31ccd2
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-10T14:02:38Z

    docs(angular.testability): add jsdoc marker to ensure it is included in docs

commit f0d3722e07d711b887e2c5c7136d1ac25794d4fd
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-10T13:30:28Z

    docs(api/index): fix strange uses of the word namespace

commit fb39e322ea49f31fab7f42e5dba9883fc68aa3ae
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-09-09T23:21:16Z

    docs(CHANGELOG.md): add upcoming breaking change

commit d1318f7dc7045ad0fa23c7e2e5a31e653b4b24b4
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-09-09T23:20:20Z

    docs(CHANGELOG.md): fix wording and remove reverted change

commit c54990ca6e1edfa02a6d1e08819ec8c3ef8fc11e
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-09-09T22:14:15Z

    docs(CHANGELOG.md): add changes for 1.3.0-rc.1 and 1.2.24

commit 3c538c1d21c43422c7b4cd9b69cb67981bce2b87
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-07-24T00:04:51Z

    feat(ngModelOptions): add allowInvalid option
    
    This option allows to write invalid values to the model instead of having them become undefined.
    Use this together with calling `ctrl.$setValidity` directly for displaying errors
    from serverside validation.
    
    Closes #8290
    Closes #8313

commit 64c3b745fba0792166f30e057f9251f263d80dac
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-09-09T19:03:27Z

    fix(ngModel): update model value with async validators correctly
    
    If the view value changed in the first digest and there are async validators,
    the view value was never applied to the model after the validators were
    resolved. Only important for tests.

commit f94d551529b7c970c38b29e3073cec4e7f6b0e00
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-09-09T19:01:15Z

    fix(ngModel): render immediately also with async validators

commit 9ad7d745ab5f6f8f43b51cacd7a238df9562246f
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-09-09T17:56:42Z

    refactor(ngModel): remove $$invalidModelValue and refactor methods
    
    - define `ngModelGet` and `ngModelSet` to already use
      the getter/setter semantics, so the rest of the code does
      not need to care about it.
    - remove `ctrl.$$invalidModelValue` to simplify the internal logic

commit 90cd1e0a1b243702a25f91c6507382fa581a5f1e
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-09T20:36:35Z

    docs: add perf todo notes from #8515

commit b3b476db7d34bc2f8b099ab5b993b1e899b9cffd
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-09-03T05:13:51Z

    perf($parse): remove getterFn wrapper for internal use
    
    Closes #8901

commit 7235329ff81f3be9cfd92ca568b2bc232a28566d
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-09-09T19:38:18Z

    docs(ngModel): update breaking change from 1.3.0-beta.11 to 1.3.0-beta.12
    
    Closes #8357

commit bd8ad0fbe81f6c280baa26a596d78e58fc7842e6
Author: Chirayu Krishnappa <chirayu@chirayuk.com>
Date:   2014-09-08T23:27:26Z

    fix($parse): disallow passing Function to Array.sort
    
    Fix the following exploit:
    
        hasOwnProperty.constructor.prototype.valueOf = valueOf.call;
        ["a", "alert(1)"].sort(hasOwnProperty.constructor);
    
    The exploit:
    • 1. Array.sort takes a comparison function and passes it 2 parameters to compare.
      2. It then calls .valueOf() if the result is not a primitive.
    • The Function object conveniently accepts two string arguments so we can use this
      to construct a function.  However, this doesn't do much unless we can execute it.
    • We set the valueOf function on Function.prototype to Function.prototype.call.
      This causes the function that we constructed to be executed when sort calls
      .valueOf() on the result of the comparison.
    
    The fix is in two parts.
    • Disallow passing unsafe objects to function calls as parameters.
    • Do not traverse the Function object when setting a path.

commit 6639ca9d6bc00a6e3a31e54c50474361ae3561c6
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-08T18:39:41Z

    fix(ngInclude): correctly add svg-namespaced template content
    
    It is now possible for ngInclude to correctly load SVG content in non-blink browsers, which do not
    sort out the namespace when parsing HTML.
    
    Closes #7538
    Closes #8981
    Closes #8997

commit 719f42e949040a03dfbfc22170976322daf99f2c
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-08T23:02:36Z

    chore(.jshintrc): add jqLiteParseHTML to globals

commit 73916108f8a7b78ce3e146a6b66d5099bb1c0ca9
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-08T22:58:02Z

    chore(.jshintrc): add jqLiteBuildFragment to globals

commit ed6373300028deda9a0878b3975699d183c1f75c
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-09T00:52:36Z

    fix(ngRepeat): preserve original position of elements that are being animated away
    
    During the recent refactoring a typo was made that broke code that detects if we are
    already removed from the DOM (animation has completed).
    
    Closes #8918
    Closes #8994

commit f33a938545b39c24d0ba4782f80516839706dd22
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-09T10:42:27Z

    chore(testabilityPatch): fix the dump fn so that it works with karma's debug.html

commit 01ef12884b92dc481776e27f8da972c3bf62eeee
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-09T10:30:42Z

    test(animateSpec): remove unused variables

commit 732d72d991cb3213cb89cb98764b06326c14fd13
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-09T00:16:45Z

    test(ngRepeat): move an existing test into the right describe block

commit 66103c8277d8f9559ba87c2a2ee3432e9cce3398
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-09T09:21:11Z

    chore(npm-shrinkwrap): safely update karma to 0.12.23

commit fee8f1c07bcd657de52a104860ead370385b1059
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-09T09:01:37Z

    chore(npm-shrinkwrap): fix karma dependencies
    
    Updating to karma 0.12.13 (in commit 408508ad2972d7f5cf131be37c87d206cf10a5b7)
    caused `iit` and `ddescribe` to crash and disconnect the browser stopping the
    test run.
    
    It appears that the problem is with one of the dependencies of karma rather
    than karma itself. At least one of the karma dependencies updated in line
    with karma's dependencies' semver specifications but subtly changed their
    behaviour to break karma.  Possibly this is related to chokidar, glob,
    minimatch or fsevents.

commit 6046e14bd22491168116e61ffdf5fd3fed5f135c
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-09-05T00:50:26Z

    refactor(ngModelController,formController): centralize and simplify logic
    
    The previous logic for async validation in
    `ngModelController` and `formController` was not maintainable:
    - control logic is in multiple parts, e.g. `ctrl.$setValidity`
      waits for end of promises and continuous the control flow
      for async validation
    - logic for updating the flags `ctrl.$error`, `ctrl.$pending`, `ctrl.$valid`
      is super complicated, especially in `formController`
    
    This refactoring makes the following changes:
    - simplify async validation: centralize control logic
      into one method in `ngModelController`:
      * remove counters `invalidCount` and `pendingCount`
      * use a flag `currentValidationRunId` to separate
        async validator runs from each other
      * use `$q.all` to determine when all async validators are done
    - centralize way how `ctrl.$modelValue` and `ctrl.$invalidModelValue`
      is updated
    - simplify `ngModelController/formCtrl.$setValidity` and merge
      `$$setPending/$$clearControlValidity/$$clearValidity/$$clearPending`
      into one method, that is used by `ngModelController` AND
      `formController`
      * remove diff calculation, always calculate the correct state anew,
        only cache the css classes that have been set to not
        trigger too many css animations.
      * remove fields from `ctrl.$error` that are valid and add private `ctrl.$$success`:
        allows to correctly separate states for valid, invalid, skipped and pending,
        especially transitively across parent forms.
    - fix bug in `ngModelController`:
      * only read out `input.validity.badInput`, but not
        `input.validity.typeMismatch`,
        to determine parser error: We still want our `email`
        validator to run event when the model is validated.
    - fix bugs in tests that were found as the logic is now consistent between
      `ngModelController` and `formController`
    
    BREAKING CHANGE:
    - `ctrl.$error` does no more contain entries for validators that were
      successful.
    - `ctrl.$setValidity` now differentiates between `true`, `false`,
      `undefined` and `null`, instead of previously only truthy vs falsy.
    
    Closes #8941

commit 2a5af502c566650234a1ca627445af7240bd3932
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-09-03T16:28:04Z

    docs($location): clarify guide regarding link handling
    
    The trick with setting `<base href=".">` has not worked since Angular 1.2.0.
    It is also misleading that it talks about `$routeProvider.otherwise`
    which is not important in this case.
    
    Related to #8869
    Closes #8908

commit 9bedeb3353969fba631ad9164edea3c38059fbda
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-09-03T06:15:09Z

    perf(extend): remove use of forEach to remove calls/closures/passing arguments
    
    Closes #8898

commit df9e60c8e7453cdca2cb5a4fa48f3981ecc23a7d
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-06-15T20:09:59Z

    feat(angular.forEach): add the array/object as the 3rd param like the native array forEach
    
    Closes #7902

commit 41cec4d68056268a5977399976738cecc343a653
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-08T14:58:47Z

    refactor(select): remove code duplication

commit 0f3ea45d738ca6d09c4ceedf2e06fdf344054b5a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-08T09:14:17Z

    docs($filter): remove duplicate documentation of register method

commit cddd48fe207257080ed23837dd334e1bf7aceaea
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-08T09:14:17Z

    docs(form): move param tag outside of main description

commit be3b62cd09e770861bf446edc0ed5932ba50f160
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-08T09:14:17Z

    chore(bower): refactor bower usage
    
    The gulp bower task in the docs app was never actually running since it couldn't
    find the bower.json file and was silently failing. Updating to a newer bower
    highlighted this issue.
    
    This commit moves the docs app specific bower components into the docs folder.
    There are only jquery and closure compiler related components in the project
    folder now.
    
    It also improves the gulp bower task to provide better feedback of progress
    and errors.

commit 40308e5935a3ad55542f6eea23b8a7e4fab3aadd
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-08T08:50:47Z

    chore(package.json): tidy up dependencies
    
    Sorted dependencies into alphabetic order. If we can keep them like this
    it will be much easier to keep track of version changes.
    
    Updated bower and gulp to newer versions.

commit f6aa1c55616b34215f562e0445e436210860ef04
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-08-30T06:11:04Z

    perf(jQuery): only trigger $destroy if a handler exists
    
    Speeds up largetable destruction by 30% (500ms) when jQuery 2.1.1 is present.
    
    Closes #8859

commit 907b8c1675865ac38dd055f3f304272e68b233d0
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-08-31T20:59:55Z

    perf($parse): calculate array lengths once at start of loop
    
    Part of #8901

commit 0f3adece3bb19f0350ab23fc740b96cd3ace8f2c
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-09-05T17:48:38Z

    refactor($http): simplify buildUrl function
    
    Closes #8955

commit e322cd9b3b8b47b95c9de3edf631bb46f919c492
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-08-29T21:02:16Z

    fix(ngModelOptions): do not trigger digest on `setViewValue` if debouncing
    
    Note that this change means that anyone watching `$viewValue` will have to
    wait for a new digest before they are aware that it has been updated.
    
    Closes #8814
    Closes #8850
    Closes #8911

commit b3b672130d4d1c6f13bdf7e58be76b2aafea2497
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-02T22:04:19Z

    fix(ngAnimate): support removing classes from SVG elements when using jQuery
    
    Fixes a regression in ngAnimate introduced in 2f4437b3, whereby SVG elements would not be able to
    have classes removed by ngAnimate methods when jQuery was loaded (without also including libraries
    which patch jQuery to support SVG elements, such as jquery-svgdom.js).
    
    This fix exports jqLiteHasClass as a private method `$$hasClass` on the `angular` global object,
    which enables ngAnimate to use this SVG-safe method for testing if the class is available.
    
    Closes #8872
    Closes #8893

commit 8b5d33dab89ce36647ed6203d76d9e0a65c52332
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-09-05T17:02:57Z

    chore(tests): update Protractor to v1.2.0

commit cbdaabfb59bf3348588d5b581f2754e0f9f034a4
Author: Vitali Tsevan <vzevan@gmail.com>
Date:   2014-09-05T09:48:49Z

    fix(orderBy): allow arrayLike objects to be ordered
    
    Closes #8944

commit c3a58a9f34919f121587540e03ecbd51b25198d4
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-09-05T00:16:11Z

    fix($location): don't call toString on null values

commit 99d95f1639b64c39231448d77209676b54e6f0be
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-08-28T20:45:21Z

    fix($location): remove an unused parameter of $location.url

commit 48e66cff4017ddf94bd0d5c17d10da319ea56ffd
Author: John Reilly <johnny_reilly@hotmail.com>
Date:   2014-08-26T09:17:01Z

    docs($location): update search description to include number param

commit adb5c6d6cc76b928436743707727ab0974d6810b
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-04-19T08:50:54Z

    fix($location): allow numeric location setter arguments
    
    Fixes #7054

commit b01a03c1b9c574f44a855dd4252af7d748539b63
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-04T15:49:16Z

    docs(guide): add sortOrder to each page
    
    Finally we can control the order of the guide pages

commit 976da56d506bb70c6168f3de759aaa00a880c8c9
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-09-04T14:48:49Z

    test(ngModel): add missing tests for ngMin/ngMax for date inputs

commit 088545c1856ce1c3ec3416965dff65077a6e0523
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-09-04T14:21:17Z

    fix(ngModel): properly parse min/max date values as strings for date inputs
    
    Due to the nature of how date objects are rendered when JSON.stringify
    is called, the resulting string contains two sets of quotes surrounding
    it. This commit fixes that issue.
    
    Closes #6755

commit b3502835039178296b730b7526e5666b66ba9156
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-09-03T19:42:44Z

    fix(ngModel): revalidate the model when min/max expression values change for date inputs
    
    Closes #6755

commit 25541c1f876a16c892d71faae11727bec7bba98c
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-09-03T19:12:47Z

    fix(ngModel): consider ngMin/ngMax values when validating number input types
    
    With this fix ngModel will treat ngMin as a min error and ngMax as a max error.
    This also means that when either of these two values is changed then ngModel will
    revaliate itself.

commit 7b273a2c978d5f5ef374f5335afab0ca7d8cfd4d
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-09-03T19:02:46Z

    fix(ngModel): revalidate the model when min/max expression values change for number inputs
    
    As of this fix if the max or min value is changed via scope or by another ngModel
    then it will trigger the model containing the min/max attributes to revalidate itself.
    
    Closes #2404

commit 3952408cf141fdaa884e99845ec2f4077cea74d4
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-04T13:23:04Z

    chore(docs): improve searching by member
    
    The keywords processor now also extracts the members (i.e. method, properties
    and events) into its own search term property. These are then used in the lunr
    search index with higher weighting that normal keywords to push services that
    contain the query term as a member higher up the search results.
    
    Closes #7661

commit 712299c2a24390e74cd5c20f51cb1d78f0233b6f
Author: The Big Red Geek <rhyneandrew@gmail.com>
Date:   2014-09-04T11:41:47Z

    fix(ngSwitch): ensure correct iterator is passed to async function
    
    Closes #8833

commit 6d1e7cdc51c074139639e870b66997fb0df4523f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-04T09:57:42Z

    fix($compile): render nested transclusion at the root of a template
    
    Closes #8914
    Closes #8925

commit 86c6be82e5508762912eb08e228410f5c1ed4d91
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-04T11:28:18Z

    docs($http): clarify overriding of default transformations
    
    Closes #8590

commit ae952fbf0be925a48743d1c925ffe4e31a42c280
Author: Smitha Milli <smitha.milli@gmail.com>
Date:   2014-08-23T15:10:21Z

    fix(numberFilter): format numbers that round to zero as nonnegative
    
    Previously when a negative number was rounded to 0 by the number filter
    it would be formated as a negative number.  This means something like
    {{ -0.01 | number: 1 }} would output -0.0.  Now it will ouput 0.0
    instead.
    
    Closes #8489

commit 73157b0a0b9369481d22c7222359cce6fbff267e
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-08-11T09:13:25Z

    docs(docs.css): improve comma spacing in TOC on mobile

commit 0ee0ce18c1a2d80064363c033403607ed31a6a37
Author: Juampy <juampy72@gmail.com>
Date:   2014-08-06T21:34:16Z

    docs($sce:unsafe): fix link to $sce docs
    
    The second link to Strict Contextual Escaping (SCE) points to a 404.
    
    Closes #8514

commit 7f87988e415a56745e01538ddef33bd4b9b79a4d
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-08-28T18:57:52Z

    docs(README): fix 'Contribution guidelines' link
    
    The current link leads to a page 'Building and Testing AngularJS'.
    This same link is also included in the 'Building AngularJS' section
    of the README where it's more relevant.

commit 9a09f1d96dd55424b2d82456ec5624ee0e0b34d6
Author: TLChan <danielsdchan@gmail.com>
Date:   2014-08-10T10:16:00Z

    docs(tutorial/step_05): improve formatting of code identifier
    
    Closes #8557

commit e96be5bfb866b8197d18a2f4bb47175a868925d3
Author: Zach Pomerantz <zmp@umich.edu>
Date:   2014-08-28T18:40:51Z

    docs(interpolate): fix link text

commit 095627ad17c7f85f723a74c38ce96674140592ea
Author: Vic Metcalfe <vic@zymsys.com>
Date:   2014-08-29T15:33:10Z

    docs(ngBlur): explain blur events

commit 1b4a2c8feec3379af2a118a996d08f3861a559c5
Author: thammin <rim_paulyoung@cyberagent.co.jp>
Date:   2014-09-03T11:21:54Z

    docs(ngSwitch): fix priority

commit b474c36e4112402f9d39b743d704d761d8135cc4
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-03T16:28:36Z

    docs(CHANGELOG.md): add breaking change for a9fcb0d0 (v1.2.13)
    
    Closes #8909

commit 007e3208355d3ea50d070392294fb81efe2ce622
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-09-03T04:53:32Z

    chore(shrink-wrap): update shrinkwrap to latest benchpress

commit f211419be6ff2181f01a66a12fbb1e55664ea898
Author: Tim Whitbeck <twhitbeck@gmail.com>
Date:   2014-09-03T16:00:53Z

    docs(ngModelController): fix $asyncValidators example
    
    Also fixes a typo (◜௰◝)
    
    Closes #8906

commit 5dd9f138c7789fa7844a939a69a44367461503a5
Author: Igor Minar <igor@angularjs.org>
Date:   2014-09-03T14:37:46Z

    chore(orderby-bp): fix the benchmark code and add jquery support

commit 821da26e18ab4dca7d5676525c35baf1ffc40776
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-03T13:56:49Z

    test($location): fix use of browserTrigger
    
    You must now pass `keys` to the function in a config object.
    This bug in the test became apparent because in newer browsers, arrays
    have a function called `keys()` and this was causing browserTrigger to
    fail. Previously it was quietly passing this test despite being wrong.

commit 953ee22f76f8c1137949ed07f36fafc5bbfeb7fe
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-08-30T11:24:30Z

    fix(ngForm): don't clear validity of whole form when removing control
    
    Calling `$$clearControlValidity` on the parent of a nested form caused the parent form
    to look like there are no more errors on the nested form even if it still had some
    inputs with errors. there is no need to call this method recursively since `$setValidity`
    will propagate the new validity state well enough.
    
    Closes #8863

commit c3064f728c5def99a424eb970fb041cd3ca9729d
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-08-30T01:07:14Z

    refactor(ngModel): get rid of revalidate
    
    Since the validation was refactored we can now work out inside
    `$commitViewValue()` whether to ignore validation by looking at whether
    the input has native validators.
    
    Closes #8856

commit 0f806d9659b5b89a4bd9493364bc36398677e939
Author: The Big Red Geek <rhyneandrew@gmail.com>
Date:   2014-08-30T05:03:13Z

    refactor(ngSwitch): remove undocumented `change` attribute from ngSwitch
    
    BREAKING CHANGE:
    
    Ever since 0df93fd, tagged in v1.0.0rc1, the ngSwitch directive has had an undocumented `change`
    attribute, used for evaluating a scope expression when the switch value changes.
    
    While it's unlikely, applications which may be using this feature should work around the removal
    by adding a custom directive which will perform the eval instead. Directive controllers are
    re-instantiated when being transcluded, so by putting the attribute on each item that you want
    to be notified of a change to, you can more or less emulate the old behaviour.
    
    Example:
    
    ```js
    angular.module("switchChangeWorkaround", []).
      directive("onSwitchChanged", function() {
        return {
          linke: function($scope, $attrs) {
            $scope.$parent.$eval($attrs.change);
          }
        };
      });
    ```
    
    ```html
    <div ng-switch="switcher">
      <div ng-switch-when="a" on-switch-changed="doSomethingInParentScope()"></div>
      <div ng-switch-when="b" on-switch-changed="doSomethingInParentScope()"></div>
    </div>
    ```
    
    Closes #8858
    Closes #8822

commit ac535549c94ec1f6d12bba6b7fb70ce781541471
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-03T10:38:44Z

    chore(package.json): update to dgeni-packages v0.9.8
    
    Closes #8860

commit d9cdb105fc37040be82c8b59d117084857df0369
Author: Leonardo Zizzamia <leonardo.zizzamia@gmail.com>
Date:   2014-08-28T02:50:17Z

    test(orderBy): implement benchmark for ngRepeat with orderBy

commit 44cf2e1904e45ec35b4358c8a04b42f1881820a7
Author: Brian Ford <btford@umich.edu>
Date:   2014-09-02T21:49:59Z

    style(ngModel): fix indentation

commit ce25ac83b404ad57f553040bb9e1374e571be47c
Author: Nicolai Skogheim <nicolai.skogheim@gmail.com>
Date:   2014-08-24T18:56:47Z

    docs(ngRepeat): update step_02.ngdoc with challenge
    
    Add a simple task for the user to better understand ng-repeat.
    
    Close #8757

commit d2d8117edd7322073f6ae3d44bf6c3a9839eae28
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-08-16T09:14:26Z

    docs($rootScope): document scope properties

commit 63fb60de86bd743791c590b27d9ab2f704cb8a57
Author: Tiago Ribeiro <tiago.ribeiro@gmail.com>
Date:   2014-08-30T14:22:07Z

    docs(changelog): fix inline formatting

commit 29714a34ab14a5d80b135e1b83eda5c566af603a
Author: Nima Mehanian <nima@mehanian.com>
Date:   2014-08-31T00:52:24Z

    docs(guide/providers): fix grammar and punctuation

commit d5686ffc48317e8456da289d19c51fdea3f39747
Author: Brian Ford <btford@umich.edu>
Date:   2014-09-02T19:10:23Z

    style(ngModel): fix spacing

commit 203ea10f9ea49d7e29569a4232d3b2a666307cd8
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-08-29T20:31:37Z

    fix(ngEventDirs): check `scope.$$phase` only on `$rootScope`
    
    Closes #8891, #8849

commit bf59d7274f4a667c5b19e6d4ba5ed2730ca2fe42
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-08-29T20:32:21Z

    fix(input): check `scope.$$phase` only on `$rootScope`

commit 995a8d39afd4636c2616015e00d3d7878bba23b7
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-09-02T17:21:41Z

    docs(errors): fix base href in $location:nobase error page

commit fc706d13d80bb40eb3dade58ea4b92dca33ce4e7
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-09-02T16:10:43Z

    fix($location): set `baseHref` in mock browser to `/`
    
    Set the default value for the base tag in the mock browser to `/`,
    as we now always require a base tag to be present for html5 mode.
    
    Fixes #8866
    Closes #8889

commit 9525d0ad1d417c481b315059f36cc041c9b415d0
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-09-02T14:37:29Z

    docs($compile): clarify linking when there are `templateUrl` directives
    
    Closes #8877
    Closes #8631

commit e0d49a31098522573dd57d230a17db084123148b
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-02T06:33:27Z

    refactor(ngRepeat): specify explicit `false` for cloneNode deepClone parameter
    
    This should provide a slight compat improvement for old versions of Opera, which did not treat the
    `false` as the default value.
    
    There is no test for this fix as Opera 11 is not a browser which runs on the CI servers.
    
    Closes #8883
    Closes #8885

commit c5b32f14d577384c3a4c01d1af16628cdfacc808
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-09-01T21:55:18Z

    docs(CHANGELOG.md): add breaking change from 5f3f25a1
    
    5f3f25a1 included a breaking change which was not documented, which is that the return value of directive
    constructors is ignored. The reason they are ignored is to ensure that the correct object is bound to when
    binding properties to the controller. It may be possible to come up with a better solution which informs
    the developer that what they are doing is wrong, rather than just breaking instead.
    
    Closes #8876
    Closes #8882
warning (3,100): Lines 1, 2, 3 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 2e0982c1ec714df4eb9668de968b20bb0db3852b
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-31T18:03:59Z

    docs(errors): fix link in the $location:nobase error page

commit b2902446eb41591f5d868846d3c5bad3a888bcba
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-30T04:54:32Z

    chore(travis): move docse2e tests into the unit tests vm
    
    we spend more time making getting the build ready than running the docs e2e tests.
    
    by piggy-backing on unit tests we'll finish the build faster

commit 202aed77700b44777516d453ca88196b1b916191
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-30T01:12:48Z

    docs(changelog): release notes for 1.3.0-RC.0 sonic-boltification

commit 271572c20eda84554e647d66bedd3437482ede82
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-29T23:58:53Z

    fix(docs): only check for SEVERE logs in tests

commit 550ba01b325fc29460030fc9c24fa00269dec2a9
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-29T23:12:38Z

    fix(docs): don't throw exception on the 404 page
    
    Closes #8518

commit b9007df59093e266c501b32ed7f99d9561026713
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-29T17:14:32Z

    refactor(locationSpec): make helper functions take an object
    
    Makes tests more readable

commit 0604bb7b7a6156e33679396e805e327662d9a178
Author: Smitha Milli <smitha.milli@gmail.com>
Date:   2014-08-23T17:57:31Z

    fix(ngRepeat): improve errors for duplicate items
    
    -Log the value that had the duplicate key, as well as the key
    The error that is thrown when items have duplicate track by keys can be
    confusing because only the duplicate key is logged.  If the user didn't
    provide that key themselves, they may not know what it is or what item
    it corresponds to.

commit 92576743eec0cef5ffdd701b83f72a61e6489c3b
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-29T18:23:25Z

    fix($animate): wait two until two digests are over until enabling animations
    
    Even when no remote templates are to be downloaded, wait until the end of the
    post digest queue before enabling animations since all $animate-triggered
    animation events perform a post digest before running animations.
    
    Closes #8844

commit c9b0bfecc99837af1c97792b3ca3408ba182b0bb
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-29T18:05:14Z

    fix(ngSwitch): avoid removing DOM nodes twice within watch operation
    
    Closes #8662

commit 2ae10f67fcde3e172f695956301ef796b68a50c2
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-29T17:59:12Z

    fix(numberFilter): pass through null and undefined values
    
    When these special values are passed through one-time binding will work correctly.
    
    BREAKING CHANGE: previously the number filter would convert null and undefined values into empty string, after this change
    these values will be passed through.
    
    Only cases when the number filter is chained with another filter that doesn't expect null/undefined will be affected. This
    should be very rare.
    
    This change will not change the visual output of the filter because the interpolation will convert the null/undefined to
    an empty string.
    
    Closes #8605
    Closes #8842
warning (5,100): Lines 3, 6, 9 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit c2aaddbe4b21348aab8c13a78cdd6aaee846ae4e
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-29T17:57:12Z

    fix(currencyFilter): pass through null and undefined values
    
    When these special values are passed through one-time binding will work correctly.
    
    BREAKING CHANGE: previously the currency filter would convert null and undefined values into empty string, after this change
    these values will be passed through.
    
    Only cases when the currency filter is chained with another filter that doesn't expect null/undefined will be affected. This
    should be very rare.
    
    This change will not change the visual output of the filter because the interpolation will convert the null/undefined to
    an empty string.
    
    Closes #8605
warning (5,100): Lines 3, 6, 9 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 6f7018d52fa4f9f9c7fa8e3035317d1239efb20f
Author: Wesley Cho <wesley.cho@gmail.com>
Date:   2014-08-29T03:42:07Z

    perf(select): execute render after $digest cycle
    
    This is an optimization to defer execution of the render function in the
    select directive after the $digest cycle completes inside the
    $watchCollection expressions.  This does a check to see if the render
    function is already registered in the $$postDigestQueue before it passes
    it into $$postDigest, guaranteeing that the DOM manipulation happens
    only in one execution after the model settles.
    
    Closes #8825

commit 4f9ac078d561b45deb1ca44dfb04fb58f97c7f27
Author: Michael Barton <mbarton.mail@gmail.com>
Date:   2014-08-29T17:48:58Z

    docs($rootScope): remove duplicate `$digest()`
    
    Closes #8840

commit 9057ed21ac8dcff6a69671ab8944957bd84f5d3c
Author: zahragh <zahragh@users.noreply.github.com>
Date:   2014-08-22T18:51:46Z

    docs(FormController): document $submitted property
    
    Closes #8732

commit 1eda18365a348c9597aafba9d195d345e4f13d1e
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-28T20:31:33Z

    fix(ngModel): always format the viewValue as a string for text, url and email types
    
    NgModel will format all scope-based values to string when setting the viewValue for
    the associated input element. The formatting, however, only applies to input elements
    that contain a text, email, url or blank input type. In the event of a null or undefined
    scope or model value, the viewValue will be set to null or undefined instead of being
    converted to an empty string.

commit 77ce5b89f97aa83c3eb1fe2e19375ef00a822015
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-06-24T13:13:59Z

    fix(input): validate minlength/maxlength for non-string values
    
    Use the viewValue rather than modelValue when validating. The viewValue should always be a string, and
    should reflect what the user has entered, or the formatted model value.
    
    BREAKING CHANGE:
    
    Always uses the viewValue when validating minlength and maxlength.
    
    Closes #7967
    Closes #8811
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit c5f1ca3d917cb89c2da19a946734685d2ea2b07b
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-27T21:22:01Z

    chore(compare-master-to-stable): make checks for bugfixes better
    
    Prevent the script from alerting you if a docs fix has something like "Fixes typo in foo", which is
    not how bugfixes are worded.
    
    Closes #8801

commit cd21602d5b1650d8be373618cb7320d697e32c4d
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-08-28T23:25:36Z

    fix(ngBindHtml): throw error if interpolation is used in expression
    
    Closes #8824

commit 5f3f25a1a6f9d4f2a66e2700df3b9c5606f1c255
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-21T22:34:02Z

    feat($compile): bind isolate scope properties to controller
    
    It is now possible to ask the $compiler's isolate scope property machinery to bind isolate
    scope properties to a controller rather than scope itself. This feature requires the use of
    controllerAs, so that the controller-bound properties may still be referenced from binding
    expressions in views.
    
    The current syntax is to prefix the scope name with a '@', like so:
    
        scope: {
            "myData": "=someData",
            "myString": "@someInterpolation",
            "myExpr": "&someExpr"
        },
        controllerAs: "someCtrl",
        bindtoController: true
    
    The putting of properties within the context of the controller will only occur if
    controllerAs is used for an isolate scope with the `bindToController` property of the
    directive definition object set to `true`.
    
    Closes #7635
    Closes #7645

commit cb73a37c7cae5cdebadf7b3ddd44c5a452495e4e
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-28T18:47:41Z

    fix($compile): use the correct namespace for transcluded svg elements
    
    This fixes the case when a directive that uses `templateUrl`
    is used inside of a transcluding directive like `ng-repeat`.
    
    Fixes #8808
    Closes #8816

commit 49455a75dc01b6b57304f14fafd476de6c2b29be
Author: Guilbert <guilbep@gmail.com>
Date:   2014-07-08T09:17:48Z

    docs(filterFilter): add note on negation

commit 85880a64900fa22a61feb926bf52de0965332ca5
Author: Julie <ju.ralph@gmail.com>
Date:   2014-06-10T05:20:47Z

    feat(testability): add $$testability service
    
    The $$testability service is a collection of methods for use when debugging
    or by automated testing tools. It is available globally through the function
    `angular.getTestability`.
    For reference, see the Angular.Dart version at
    https://github.com/angular/angular.dart/pull/1191

commit 46343c603db6192daf5303b92eb664749326c7e6
Author: Colin Casey <casey.colin@gmail.com>
Date:   2013-09-21T19:42:12Z

    feat(filterFilter): pass index to function predicate
    
    Closes #654

commit 3b5d75c021e21fa6ec4dc6c47b8eafa55680ea63
Author: Erin Altenhof-Long <ealtenhof@google.com>
Date:   2014-06-12T19:01:29Z

    feat(ngRoute): alias string as redirectTo property in .otherwise()
    
    Allow `.otherwise()` to interpret a string parameter
    as the `redirectTo` property
    
    Closes #7794

commit 719c747cd892ee933e7e414a7dc97e657b88317d
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-27T22:29:39Z

    fix(ngEventDirs): execute `blur` and `focus` expression using `scope.$evalAsync`
    
    BREAKING CHANGE:
    The `blur` and `focus` event fire synchronously, also during DOM operations
    that remove elements. This lead to errors as the Angular model was not
    in a consistent state. See this [fiddle](http://jsfiddle.net/fq1dq5yb/) for a demo.
    
    This change executes the expression of those events using
    `scope.$evalAsync` if an `$apply` is in progress, otherwise
    keeps the old behavior.
    
    Fixes #4979
    Fixes #5945
    Closes #8803
    Closes #6910
    Closes #5402

commit 2137542e0975212bea893bb94e1ef87e56b8db07
Author: Tim Kindberg <timkindberg@gmail.com>
Date:   2014-08-28T03:37:02Z

    docs(ngModelOptions): fix example

commit ab878a6c038f47b95f3a7e85a4fdb599e0c73e63
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-08-22T01:18:06Z

    fix(ngModel): allow non-assignable binding when getterSetter is used
    
    Closes #8704

commit 474a0337bd1c995fd31f53936a8a5a6ed4d10989
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-28T16:30:29Z

    chore(benchmarks): disable debugInfo in largetable benchmark

commit 97a1b399b727ebb7f5c4b3ae690c4641731943df
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-28T15:25:15Z

    test($animate): add tests for noop enaled and cancel methods

commit c6bde520067ec66e7360a58feba5cc4fa18718da
Author: Brian Ford <btford@umich.edu>
Date:   2014-08-27T20:16:39Z

    docs(debugInfo): add docs for $compileProvider.debugInfoEnabled()

commit 563be7e8798a0963cd1fa5ff3b4d92f1d2bf066b
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-08-27T21:37:54Z

    refactor(ngBind): name link and compile functions
    
    For easier debugging.

commit e0489abd8d9e4971ae23cc38805a92d227d1f3a1
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-08-27T21:06:27Z

    perf($compile): add debug classes in compile phase
    
    In a93f03d and d37f103 we changed the compiler and ngBind to add debugging CSS classes (i.e. ng-scope, ng-binding) in linking function. This simplified the code and made sense under the original assumptions that the debug info will be disabled by default. That is however not the case - debug info is enabled by default.
    
    When debug info is enabled, this change improves the largetable-bp
    benchmark by ~580ms, that is 30% faster.
    Measuring the “create” phase, 25 loops, meantime ~1920ms -> ~1340ms.
    
    This change does not affect performance when debug info is disabled.
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 36a547b852a7d254535e2d203cffe10f2e5c5617
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-08-26T19:15:50Z

    refactor: remove doReload arg used only for testing
    
    We run unit tests in “strict” mode and thus can’t monkey-patch `window.location` nor `window.location.reload`. In order to avoid full page reload, we could pass location as argument, or another level of indirection, something like this:
    ```js
    var ourGlobalFunkyLocation = window.location;
    function reloadWithDebugInfo() {
      window.name = 'NG_ENABLE_DEBUG_INFO!' + window.name;
      ourGlobalFunkyLocation.reload();
    }
    
    // in the test
    ourGlobalFunkyLocation = {
      reload: function() {}
    };
    reloadWithDebugInfo();
    ourGlobalFunkyLocation = window.location;
    ```
    
    I don’t think any of these make sense, just so that we can test setting `window.name`. If the `reloadWithDebugInfo` function was more complicated, I would do it.
    
    I don’t think it’s worthy to confuse production code with extra logic which purpose was only to make testing possible.
warning (3,100): Lines 1, 17, 19 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 2ab0d5d370fb0ae4e7037eb4ed85d96b71303556
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-08-25T07:28:51Z

    test(e2e): fix by.binding() locators
    
    After upgrading, Protractor requires exact string that is used in the binding.

commit ac68ee49c1d1582e2e152c919032394900c7feb3
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-08-26T21:39:22Z

    chore(deps): update protractor to 1.1.1

commit 41c1b8858f02c7310bfabdd545ebb28e90eb4258
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-08-23T06:37:34Z

    feat: add angular.reloadWithDebugInfo()

commit fce8915f397b1f0ffdc99d7a63a72fee740e03a8
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-08-27T00:55:46Z

    test(ngClass): dealoc elements

commit d4dd5dfa1824b9b2412946cace025b8cab8a064d
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-08-27T00:55:04Z

    test(input): dealoc elements

commit a1e5cd5fe3906ebee8c400247a1f793d3e2239fb
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-08-23T06:37:34Z

    feat($compile): allow disabling scope info
    
    The compiler adds scope information (`ng-scope` CSS class and `$scope` data property) to elements
    when the are bound to the scope. This is mostly to aid debugging tools such as Batarang. In
    production this should be unnecesary and adds a performance penalty.
    
    In the bench/apps/largetable-bp this change caused an improvement of ~100ms (7%).
    
    This can be now disabled by calling `$compileProvider.debugInfoEnabled(false)`
    in a module `config` block:
    ```
    someModule.config(['$compileProvider', function($compileProvider) {
      $compileProvider.debugInfoEnabled(false);
    }]);
    ```
    
    In the bench/apps/largetable-bp benchmark this change, with debug info disabled,
    improved by ~120ms, that is ~10%.
    Measuring the "create" phase, 25 loops, mean time ~1200ms -> ~1080ms.

commit 3660fd0912d3ccf6def8c9f02d8d4c0621c8d91f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-08-23T06:37:34Z

    feat($compile/ngBind): allow disabling binding info
    
    The compiler and ngBind directives add binding information (`ng-binding`
    CSS class and `$binding` data property) to elements when they are bound to
    the scope. This is only to aid testing and debugging for tools such as
    Protractor and Batarang. In production this is unnecessary and add a
    performance penalty.
    
    This can be now disabled by calling `$compileProvider.debugInfoEnabled(false)`
    in a module `config` block:
    ```
    someModule.config(['$compileProvider', function($compileProvider) {
      $compileProvider.debugInfoEnabled(false);
    }]);
    ```
    
    In the bench/apps/largetable-bp benchmark this change, with debug info disabled,
    improved by ~140ms, that is 10%.
    Measuring the "create" phase, 25 loops, mean time ~1340ms -> ~1200ms.
    
    We were storing the whole `interpolationFn` in the `$binding` data on
    elements but this function was bringing a lot of closure variables with it
    and so was consuming unwanted amounts of memory.
    
    Now we are only storing the parsed interpolation expressions from the
    binding (i.e. the values of `interpolationFn.expressions`).
    
    BREAKING CHANGE:
    The value of `$binding` data property on an element is always an array now
    and the expressions do not include the curly braces `{{ ... }}`.

commit 4bca4c44b95a7435722605a750804043f2960160
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-28T00:31:07Z

    fix($animate): ensure guarded animations consider AJAX requests upon bootstrap
    
    Prior to this fix when an Angular application is bootstrapped it would only
    place an animation guard to prevent animations from running when the application
    starts for the first two digest cycles. However, if any controllers or directives,
    that are executed upon boostrap, trigger any remote code to be downloaded (via $http)
    then the guard does not put that into consideration. This fix now properly addresses
    that circumstance and removes the guard once all outbound HTTP requests are complete
    when an Angular application is bootstrapped.
    
    Closes #8275
    Closes #5262

commit a70e2833ea276107b11aafea96ef4a6724ad4d83
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-12T16:40:17Z

    feat($templateRequest): introduce the $templateRequest service
    
    This handy service is designed to download and cache template contents
    and to throw an error when a template request fails.
    
    BREAKING CHANGE
    
    Angular will now throw a $compile minErr each a template fails to download
    for ngView, directives and ngMessage template requests. This changes the former
    behavior of silently ignoring failed HTTP requests--or when the template itself
    is empty. Please ensure that all directive, ngView and ngMessage code now properly
    addresses this scenario. NgInclude is uneffected from this change.

commit 3be00df495f6eed3b3d9587ebab1fdd633e94e08
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-26T22:23:47Z

    fix($browser): detect changes to the browser url that happened in sync
    
    Closes #6976.

commit d8a02f998708684bef6559f308046d418e615dc7
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-27T20:57:36Z

    chore(build): uprade closure-compiler to v20140814
    
    no significant change in code size

commit a4520a745d917c77f1d12cdbce48272c643f7255
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-27T18:15:39Z

    fix(Angular): remove duplicate nodeName_ references
    
    I forgot to remove the variable declaration in previous nodeName_ commit.

commit ea6fc6e69c2a2aa213c71ed4e917a0d54d064e4c
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-22T22:17:55Z

    feat($http): implement mechanism for coalescing calls to $apply in $http
    
    When multiple responses are received within a short window from each other, it can be wasteful to
    perform full dirty-checking cycles for each individual response. In order to prevent this, it is
    now possible to coalesce calls to $apply for responses which occur close together.
    
    This behaviour is opt-in, and the default is disabled, in order to avoid breaking tests or
    applications.
    
    In order to activate coalesced apply in tests or in an application, simply perform the following
    steps during configuration.
    
       angular.module('myFancyApp', []).
         config(function($httpProvider) {
           $httpProvider.useApplyAsync(true);
         });
    
    OR:
    
       angular.mock.module(function($httpProvider) {
         $httpProvider.useApplyAsync(true);
       });
    
    Closes #8736
    Closes #7634
    Closes #5297

commit 2ae4f40be1803d999ca2a8cc30ec17ff19ea6d86
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-07-19T15:21:31Z

    feat(ngModel): provide validation API functions for sync and async validations
    
    This commit introduces a 2nd validation queue called `$asyncValidators`. Each time a value
    is processed by the validation pipeline, if all synchronous `$validators` succeed, the value
    is then passed through the `$asyncValidators` validation queue. These validators should return
    a promise. Rejection of a validation promise indicates a failed validation.

commit db044c408a7f8082758b96ab739348810c36e15a
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-19T04:04:59Z

    fix(ngModel): treat undefined parse responses as parse errors
    
    With this commit, ngModel will now handle parsing first and then validation
    afterwards once the parsing is successful. If any parser along the way returns
    `undefined` then ngModel will break the chain of parsing and register a
    a parser error represented by the type of input that is being collected
    (e.g. number, date, datetime, url, etc...). If a parser fails for a standard
    text input field then an error of `parse` will be placed on `model.$error`.
    
    BREAKING CHANGE
    
    Any parser code from before that returned an `undefined` value
    (or nothing at all) will now cause a parser failure. When this occurs
    none of the validators present in `$validators` will run until the parser
    error is gone.

commit 0e44ac2de01fc66e970133d98962b62ef8be6fbd
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-26T20:40:44Z

    refactor(hashKey): don't generate memory garbage
    
    we now store both the object type and the id as the hashkey and return it for all objects.
    
    for primitives we still have to do string concatination because we can't use expandos on them to
    store the hashkey

commit 5a1a0c96220101b5e040f0755e5eb401e2c73f65
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-26T16:55:48Z

    perf(nodeName_): simplify the code and reduce the number of DOM calls

commit 4ebbd7e210a45619a953b5e4b0ceba0e2ece59e2
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-26T16:54:16Z

    refactor(nodeName_): remove IE8 specific branch

commit 5f90340abb78aa08dde4876328bcc00e46232e46
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-26T20:15:28Z

    fix(input): allow to use seconds in `input[time]` and `input[datetime-local]`
    
    The HTML5 spec allows to use seconds for `input[time]` and `input[datetime-local]`,
    even though they are not displayed by all browsers.
    
    Related to #8447.

commit cc6fc199f5abaacdf781aa03634337d776eb0fc9
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-25T18:10:59Z

    feat(input): allow to define the timezone for parsing dates
    
    Angular used to always use the browser timezone when parsing
    `input[date]`, `input[time]`, … The timezone can now be changed
    to `UTC` via `ngModelOptions`.
    
    Closes #8447.

commit 29f0b568debab7810752969d363d337099e96cdc
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-26T17:38:28Z

    fix(input): use year 1970 instead of 1900 for `input[time]`
    
    BREAKING CHANGE:
    
    According to the HTML5 spec `input[time]` should create dates
    based on the year 1970 (used to be based on the year 1900).
    
    Related to #8447.

commit 4739b1d9daebfd094b6181c5f2cb52ff71e31c61
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-25T18:09:58Z

    feat(filter): allow to define the timezone for formatting dates
    
    Angular used to always use the browser timezone for
    `dateFilter`. An additional parameter was added to allow to use
    `UTC` timezone instead.
    
    Related to #8447.

commit feed7d694441419b99e876188c36aeff1ae05090
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-26T20:47:34Z

    chore(tests): use jquery again in e2e tests
    
    jQuery was not included in e2e tests, but we did not notice it
    as Angular fell back to jqlite…

commit 0462b688f92fc2bc566aaf4d84fc7fd9fd0da7ee
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-08-21T23:02:04Z

    chore($q): replace plain TypeError with minErr+TypeError in cyclical resolve check

commit 1b331f3729364d6cd6a547d60698cdeb24635138
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-08-21T18:31:31Z

    chore($q): convert thrown Error to $minErr when calling $q constructor without resolver

commit a6bd4bc866a18f860c7548fa1b3f6d4c2a953416
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-08-21T19:23:24Z

    feat(minErr): allow specifying ErrorConstructor in minErr constructor
    
    In some cases, the type of Error thrown by minErr is meaningful, such as in $q where a TypeError
    is sometimes required. This fix allows providing an error constructor as the second argument to
    minErr, which will be used to construct the error that gets returned by the factory function.

commit 23da614043fe5dcf0be132b86466eecb11c766a2
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-16T15:21:56Z

    fix($animate): use $timeout to handle the delay within staggering animations
    
    When transition-delay and animation-delay were used to drive the staggering
    animation the result was unpredictable at times due to the browser not being
    able to register the generated delay styles in time. This caused a hard to
    track down bug that didn't have a solid solution when styles were being used.
    
    This fix ensures that stagger delays are handled by the $timeout service.
    
    Closes #7228
    Closes #7547
    Closes #8297
    Closes #8547
    
    BREAKING CHANGE
    
    If any stagger code consisted of having BOTH transition staggers and delay staggers
    together then that will not work the same way. Angular will now instead choose
    the highest stagger delay value and set the timeout to wait for that before
    applying the active CSS class.

commit bf0f5502b1bbfddc5cdd2f138efd9188b8c652a9
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-16T03:45:29Z

    feat($animate): use promises instead of callbacks for animations
    
    The $animate service (both the service inside of ng and ngAnimate) now
    makes use of promises instead of callback functions.
    
    BREAKING CHANGE
    
    Both the API for the cancallation method and the done callback for
    $animate animations is different. Instead of using a callback function
    for each of the $animate animation methods, a promise is used instead.
    
    ```js
    //before
    $animate.enter(element, container, null, callbackFn);
    
    //after
    $animate.enter(element, container).then(callbackFn);
    ```
    
    The animation can now be cancelled via `$animate.cancel(promise)`.
    
    ```js
    //before
    var cancelFn = $animate.enter(element, container);
    cancelFn(); //cancels the animation
    
    //after
    var promise = $animate.enter(element, container);
    $animate.cancel(promise); //cancels the animation
    ```

commit 2f4437b3a149eafb899f25933bd6c713b167d10e
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-16T01:16:43Z

    feat($animate): coalesce concurrent class-based animations within a digest loop
    
    All class-based animation methods (addClass, removeClass and setClass) on $animate
    are now processed after the next digest occurs. This fix prevents any sequencing
    errors from occuring from excessive calls to $animate.addClass, $animate.remoteClass
    or $animate.setClass.
    
    BREAKING CHANGE
    
    $animate.addClass, $animate.removeClass and $animate.setClass will no longer start the animation
    right after being called in the directive code. The animation will only commence once a digest
    has passed. This means that all animation-related testing code requires an extra digest to kick
    off the animation.
    
    ```js
    //before this fix
    $animate.addClass(element, 'super');
    expect(element).toHaveClass('super');
    
    //now
    $animate.addClass(element, 'super');
    $rootScope.$digest();
    expect(element).toHaveClass('super');
    ```
    
    $animate will also tally the amount of times classes are added and removed and only animate
    the left over classes once the digest kicks in. This means that for any directive code that
    adds and removes the same CSS class on the same element then this may result in no animation
    being triggered at all.
    
    ```js
    $animate.addClass(element, 'klass');
    $animate.removeClass(element, 'klass');
    
    $rootScope.$digest();
    
    //nothing happens...
    ```

commit d0b41890bf1c60c3abf242fc2bd30d530650b765
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-26T14:29:47Z

    chore(ngAnimate): fix if statement whitespacing

commit 7ef2921caee2be24102e153f22ea79d679f582cb
Author: grsmvg <grsmvg@users.noreply.github.com>
Date:   2014-08-26T07:45:10Z

    docs(form): add dollar sign back to setSubmitted()
    
    Dollar sign was missing for setSubmitted() due to fc732564640231fb59dcd7e432093c3336083653, just
    adding it back in ヽ(^。^)ノ
    
    Closes #8772

commit 5e15b11509888f42b5929086cfc45ac0246d1fdf
Author: Richard Harrington <rwharrington87@gmail.com>
Date:   2014-08-26T05:00:53Z

    refactor($injector): remove unused strictDi argument from createInternalInjector
    
    createInternalInjector does not specify the formal parameter `strictDi`, and instead uses the binding
    from the parent function's formal parameters, making this parameter unnecessary.
    
    Closes #8771
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 42f28751e0dea552457da3f32b4d107ec6fc8818
Author: dennishall1 <dennis.hall@razorfish.com>
Date:   2014-08-26T02:56:50Z

    docs(dateFilter): add example of string literals in format string
    
    Also changes the wording to include the word "escaped" and "escape", which may help users find the
    information they're looking for via searching. (ﾉ◕ヮ◕)ﾉ*:･ﾟ✧
    
    Closes #8770

commit b728030be0dbdd0639bd49091b774d4665eecb27
Author: Akhlesh <akhlesh.sims@gmail.com>
Date:   2014-08-26T02:41:05Z

    docs(guide/directive): update since 'EA' is now the default restrict value
    
    11f5aeeee952a395edaf54e3277674f211a82fc7 changed the compiler to use 'EA' as a 'restrict'
    value if not specified in the directive object, and the directive guide needed some slight
    changes to address this.
    
    Closes #8769

commit fdf9989f7cf1ed81982a788b75a338ac33334571
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-08-23T03:50:53Z

    perf($compile): only iterate over elements with link functions
    
    Closes #8741

commit addfc567fd9b5c32913db18c8031fdd1b0bb3f71
Author: Richard Harrington <rwharrington87@gmail.com>
Date:   2014-08-24T16:11:06Z

    refactor($injector): remove unused invoke queue variable
    
    Closes #8755

commit 8ac90357a66ae0c62dbfe6db2c6eaf1d600ecc65
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-08-09T20:55:21Z

    fix($parse): properly handle dots at the end of identifiers
    
    Fixes #4613
    Fixes #4912
    Closes #8559

commit 525a8f851ee5c7a138493c6da7cf09df35c37fcd
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-08-23T06:06:33Z

    docs($compile): fix grammar and specify version for deprecation

commit fc8d6d75ab899870499d7ff740c717c3ce643423
Author: Brian Ford <btford@umich.edu>
Date:   2014-08-22T22:52:26Z

    docs(changelog): release notes for 1.2.23 superficial-malady

commit b93601e691e6f5e042b1d26e04bd330fab9e1120
Author: Brian Ford <btford@umich.edu>
Date:   2014-08-22T22:45:54Z

    docs(changelog): release notes for 1.3.0-beta.19 rafter-ascension

commit 1a2caad922fe6162e7f329bc2e632e6b5246f032
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-14T22:13:50Z

    chore(mocks): remove helper fn angular.mocks.clearData
    
    we don't need this any more because Karma reloads the iframe after each test run
    
    Related to #8532
    Closes #8618

commit ffbd276d6def6ff35bfdb30553346e985f4a0de6
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-22T18:44:36Z

    fix($compile): use the correct namespace for transcluded svg elements
    
    Via transclusion, svg elements can occur outside an `<svg>` container in an
    Angular template but are put into an `<svg>` container through compilation
    and linking.
    
    E.g.
    Given that `svg-container` is a transcluding directive with
    the following template:
    ```
    <svg ng-transclude></svg>
    ```
    
    The following markup creates a `<circle>` inside of an `<svg>` element
    during runtime:
    ```
    <svg-container>
      <circle></circle>
    </svg-container>
    ```
    
    However, this produces non working `<circle>` elements, as svg elements
    need to be created inside of an `<svg>` element.
    
    This change detects for most cases the correct namespace of transcluded content
    and recreates that content in the correct `<svg>` container
    when needed during compilation. For special cases it adds an addition argument
    to `$transclude` that allows to specify the future parent node of elements
    that will be cloned and attached using the `cloneAttachFn`.
    
    Related to #8494
    Closes #8716

commit 75c4cbf81fcd6d49656d3cb044e59e5fd24e0479
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-22T18:43:58Z

    refactor($compile): rename `directive.type` to `directive.templateNamespace`
    
    Also corrects the tests for MathML that use `directive.templateNamespace`.
    
    BREAKING CHANGE (within 1.3.0-beta): `directive.type` was renamed to `directive.templateNamespace`
    
    The property name `type` was too general.

commit 642af96c488aca5b348aab4d373978f267f8128a
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-08-22T01:41:00Z

    refactor(Angular): make NaN check in date equality cleaner
    
    Closes #8718

commit 0c4997f7d87e85f838a0827b54930cd377c8dcc6
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-22T18:46:45Z

    style: name anonymous fn that causes initial digest for better debugging/profiling

commit d713ad1b6607389649fbb8d12ac103565b02a1d4
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-22T13:26:41Z

    fix(ngRepeat): allow aliasAs identifiers which contain but do not match reserved words
    
    Currently if a reserved word occurs anywhere within the aliasAs identifier, we throw. This CL fixes
    this behaviour by allowing these identifiers, since they are technically perfectly valid.
    
    Closes #8729

commit 066c049957a8af2fe449040eca2f1cb499655e32
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-08-22T07:35:35Z

    fix(input): use lowercase method to account for undefined type

commit 9352bdfdafd78d976472f853f9e1173745d31730
Author: danrbergman <danrbergman@gmail.com>
Date:   2014-08-22T03:05:57Z

    docs(guide/module): update tag in description
    
    the reference to 'myApp' module changed in the example from <html> to a <div>. Updating description
    to reflect the new <div> tag.
    
    Closes #8720

commit b8b8411b1518edd7493678a3d90a991ab64123a5
Author: danrbergman <danrbergman@gmail.com>
Date:   2014-08-19T15:26:53Z

    docs(guide/module): make the use of `ng-app` explicit in example
    
    Helpful for people new to Angular to see the ng-app declaration in context with the expression
    example. This will help illustrate the "Important thing to notice" point which follows: "The
    reference to myApp module in <html ng-app="myApp">. This is what bootstraps the app using your
    module."
    
    Closes #8673

commit 693e846add5089d0e516604ae4a109e445fd3664
Author: Sekib Omazic <sekib.omazic@gmail.com>
Date:   2014-08-21T23:40:36Z

    fix(Angular): make Date comparison in equals() NaN-aware
    
    Make angular.equals() Date comparison NaN-aware to prevent infinite digest errors when a dealy watched
    date has an invalid value.
    
    Closes #8650
    Closes #8715
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit fdeaa74c6c5567a0cbf209eb4cb8adb4d8938d33
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-08-21T00:24:08Z

    chore(shrinkwrap): add angular-benchpress to shrinkwrap

commit 09de7b5db466498becb295ecf5c1d0a698b1512c
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-07-29T18:36:13Z

    feat($compile): use allOrNothing interpolation for ngAttr*
    
    allOrNothing interpolation is now used for ng-attr-*, under all circumstances. This prevents
    uninitialized attributes from being added to the DOM with invalid values which cause errors
    to be shown.
    
    BREAKING CHANGE:
    
    Now, ng-attr-* will never add the attribute to the DOM if any of the interpolated expressions
    evaluate to `undefined`.
    
    To work around this, initialize values which are intended to be the empty string with the
    empty string:
    
    For example, given the following markup:
    
        <div ng-attr-style="border-radius: {{value}}{{units}}"></div>
    
    If $scope.value is `4`, and $scope.units is undefined, the resulting markup is unchanged:
    
        <div ng-attr-style="border-radius: {{value}}{{units}}"></div>
    
    However, if $scope.units is `""`, then the resulting markup is updated:
    
        <div ng-attr-style="border-radius: {{value}}{{units}}" style="border-radius: 4"></div>
    
    Closes #8376
    Closes #8399

commit a7fb357fa122e0a056ce1de838a2dfaf1ebc2953
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-07-18T01:44:48Z

    fix(input): by default, do not trim input[type=password] values
    
    Do not trim input[type=password] values
    
    BREAKING CHANGE:
    
    Previously, input[type=password] would trim values by default, and would require an explicit ng-trim="false"
    to disable the trimming behaviour. After this CL, ng-trim no longer effects input[type=password], and will
    never trim the password value.
    
    Closes #8250
    Closes #8230
warning (7,100): Lines 5, 6 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 09b298705f74255aff55bb7e4ba200c4200d712d
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-01T01:34:47Z

    fix(ngRepeat): make allowed aliasAs expressions more strict
    
    Ensure that aliasAs expressions are valid simple identifiers. These are still assigned to $scope in the same way
    that they were previously, however now you won't accidentally create a property named "filtered.collection".
    
    This change additionally restricts identifiers to prevent the use of certain ECMAScript reserved words ("null",
    "undefined", "this" --- should probably add "super", "try", "catch" and "finally" there too), as well as certain
    properties used by $scope or ngRepeat, including $parent, $index, $even, $odd, $first, $middle, or $last.
    
    Closes #8438
    Closes #8440
warning (3,100): There are 5 lines in the commit body that are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit b674003f41d3a4f2727737574ea429a280e7b89a
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-19T20:11:42Z

    chore(protractor): enable testing ng-app-included examples
    
    /cc @petebacondarwin / @juliemr please review :>
    
    Blocks #8673
    Closes #8677

commit 787c5a76dcb035277d008584ee8f908c83f213f0
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-21T22:34:02Z

    feat($compile): bind isolate scope properties to controller
    
    It is now possible to ask the $compiler's isolate scope property machinery to bind isolate
    scope properties to a controller rather than scope itself. This feature requires the use of
    controllerAs, so that the controller-bound properties may still be referenced from binding
    expressions in views.
    
    The current syntax is to prefix the scope name with a '@', like so:
    
        scope: {
            "myData": "=someData",
            "myString": "@someInterpolation",
            "myExpr": "&someExpr"
        },
        controllerAs: "someCtrl",
        bindtoController: true
    
    The putting of properties within the context of the controller will only occur if
    controllerAs is used for an isolate scope with the `bindToController` property of the
    directive definition object set to `true`.
    
    Closes #7635
    Closes #7645

commit dfbe69c45a391b52d7c539243d92fdbb128c17fd
Author: Casey Flynn <cflynn.us@gmail.com>
Date:   2014-08-21T19:19:59Z

    docs($interval): fix typo in example
    
    It's not "nis", it's "is"! 〜(￣▽￣)〜
    
    Closes #8711

commit 1339c11e36d9b9d23b26b98e90b523ab99901cfe
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-08-02T02:39:40Z

    refactor($q): make $q Promises A+ v1.1 compilant
    
    The Promises A+ 1.1 spec introduces new constraints that would cause $q to fail,
    particularly specs 2.3.1 and 2.3.3.
    
    Newly satisfied requirements:
    
     * "then" functions that return the same fulfilled/rejected promise
    	will fail with a TypeError
     * Support for edge cases where "then" is a value other than function
    
    Full 1.1 spec: https://github.com/promises-aplus/promises-spec/tree/1.1.0
    
    This commit also modifies the adapter to use "resolve" method instead of "fulfill"

commit a603e202cc7e048c2ab6f12dee1cc8f277cf6f4f
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-21T01:22:19Z

    fix(copy): clear array destinations correctly for non-array sources
    
    Closes #8610
    Closes #8702

commit 0872388a1b88b8637fdb0fb1ebbee269bead0508
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-08-20T23:23:13Z

    fix(minErr): encode btstrpd error input to strip angle brackets
    
    The $sanitize service was returning an empty string to the error page
    because the input was usually a single html tag (sometimes it could be
    `document`). This fix replaces angle brackets with html entities.
    
    Closes #8683

commit 36230194be8aa417b0af33d618060829a75c4c5f
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-07T14:13:01Z

    fix(forEach): match behaviour of Array.prototype.forEach (ignore missing properties)
    
    Array.prototype.forEach will not invoke the callback function if the properety is not present in the
    object. Because of this, we have the illusion of not iterating over non-added properties in a sparse
    array.
    
    From ECMAScript:
    
    9. Repeat while k < len
         a. Let Pk be ToString(k).
         b. Let kPresent be HasProperty(O, Pk).
         c. ReturnIfAbrupt(kPresent).
         d. If kPresent is true, then
                i. Let kValue be Get(O, Pk)
                ... (steps for invoking the function and aborting if it throws)
    
    Closes #8510
    Closes #8522
    Closes #8525

commit 14b3db369edd0bb6ac6f318d66f3b422a07757f9
Author: Henrik Nyh <henrik@nyh.se>
Date:   2014-08-19T09:23:34Z

    docs(ngDisabled): clarify "don't do this" example
    
    It's not clear until you read the whole thing that it's an explanation
    of what *not* to do and why, so if you scan the page from the top, you
    may use this bad solution.

commit a9d227120dc2d433372da415a450e56b783b57a0
Author: Brian Ford <btford@umich.edu>
Date:   2014-08-19T23:07:13Z

    fix(linky): handle quotes around email addresses
    
    Closes #8520

commit 05791c0133a8422f0a95c240488b99d6c81110de
Author: mishoo78 <misutkame@gmail.com>
Date:   2014-08-20T16:27:07Z

    docs(ngMock): note that inject/module helpers only defined for jasmine / mocha
    
    Closes #8694

commit 00d5fde49ca50eb777ac61541bdd9cc68fd52f20
Author: Ole Weitz <git@kasoban.de>
Date:   2014-07-16T11:05:54Z

    docs($cacheFactory): prevent example breaking on key update
    
    The example for $cacheFactory breaks when a user tries to update a value for a key.
    Setting a new value for an existing key results in duplicate key entries in the key array, thus
    breaking the ng-repeat directive. With this fix the key is only added if it isn't contained in the
    cache.
    
    Closes #8214

commit 8863b9d04c722b278fa93c5d66ad1e578ad6eb1f
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-03T23:05:41Z

    perf($parse): don't bind filters to a context
    
    This change gives us ~10% boost in Chrome, less or nothing in other browsers.
    
    BREAKING CHANGE:  `this` in filters is now undefined and no longer the scope
    
    It's a bad practice for filters to have hidden dependencies, so pulling stuff from scope directly
    is not a good idea. Scope being the filter context was never documented as public api, so we don't
    expect that any significant code depends on this behavior.
    
    If an existing filter has a dependency on the scope instance, the scope reference can
    be passed into the filter as a filter argument (this is highly discouraged for new code):
    
    Before: `{{ user.name | customFilter }}`
    After: `{{ user.name | customFilter:this }}`

commit d18b2819768e467897dee7bc223876ca23ea71b1
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-20T01:17:48Z

    fix($location): rewrite relative URI correctly if path==='/' in legacy html5Mode
    
    Currently, legacy browsers get to use a clever scheme for resolving relative URIs in html5Mode,
    and resolve the URI relative to $location.path().
    
    Currently, $location.path() can be '/' under certain circumstances, which means that when we
    split $location.path() on '/' and later join by '/' after adding another path component,
    we end up with '//pathComponent'. $$rewrite fails to deal with this correctly, and effectively
    the $location is never changed from the root path.
    
    This CL corrects this by ensuring that the duplicate '/' situation does not occur when resolving
    relative URIs.
    
    Closes #8684

commit f02f7d9c15deea9c5d83212301e2a5e18223bbe5
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-07-18T03:30:28Z

    fix($compile): update the jQuery .context when an element is replaced by replace:true directive
    
    .context is a deprecated jQuery api still being used by at least live() queries, so
    we need to keep it in up to date during replacement.
    
    Because of the if check, we can be sure that we replace the context only when jQuery is being
    used and the context property is set to the element being replaced.
    
    Closes #8253
    Closes #7900

commit 7eae29e5ab478ccb7e02fee8311f8b99ea1d165d
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-08-18T11:04:31Z

    perf($rootScope): do not use `Function::call` when not needed
    
    When a `$watchGroup` delegates the call to a `$watch`, there is no
    need to keep the context of `this`

commit 94b5c9f00edff7fa631d09316ceb9c7fd4c6426a
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-08-18T11:02:38Z

    perf($interpolate): do not keep empty separators
    
    Do not keep empty separators and keep references to where
    each expression goes

commit 5b77e30c1ac49be7b079b82527a5631f68bac904
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-19T22:49:35Z

    fix($location): don't call `indexOf()` of undefined `href` attribute
    
    Closes #7721
    Closes #8681

commit b7e82a33eee03fc683f982c6ee13d15d88b07f67
Author: Brian Ford <btford@umich.edu>
Date:   2014-08-19T20:44:48Z

    fix($sanitize): sanitize javascript urls with comments
    
    Closes #8274

commit 6fdaa3d5a6030eec006eabc9fca7c1875014945c
Author: Marty Kane <marty.kane@gmail.com>
Date:   2014-08-19T20:34:22Z

    docs(guide/di): correct a few awkward sentences
    
    Closes #8678

commit 28b54bbfbf958f3a0249f41d8643f4bcf8e3cab5
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-19T04:49:54Z

    test(jqLite): add test for #wrap() when mutliple elements are being wrapped

commit 77d3e7544642396d868aa49b85f0c027e8057bd7
Author: chrisrhoden <carhoden@gmail.com>
Date:   2013-09-29T20:19:07Z

    fix(jqLite): clone wrapNode in jqlite/wrap
    
    Change jqLite's implementation of wrap() to clone the wrapNode before
    wrapping the target element in it.
    Match jQuery's wrap() behavior and prevent accidentally attaching
    target element to the DOM as a side effect.
    
    Closes #3860
    Closes #4194

commit 1bdca93d708ce9441b26d00e564210755395edf7
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-18T17:39:33Z

    fix(jqLite): revert the #ready() optimization until jQuery does the same
    
    The change unfortunatelly makes us incompatible with jQuery which always falls back to onLoad.
    
    Not falling back to onLoad is a possible breaking change because if Angular was added to the document during DOMContentLoaded
    document.readyState at this point is 'interactive' which we'd need to add to our check, but more importantly if more scripts
    are added during DOMContentLoaded these won't be loaded before we bootstrap, which can cause angular modules not to be found
    during bootstrap.
    
    This load ordering issues is really just a cornercase that should be handled via manual bootstrap, but until jQuery has the same
    behavior we shouldn't do something else.
warning (5,100): There are 4 lines in the commit body that are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit bf1a57ad4822bb152fdd4d2fb54c0689e466481b
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-11T15:50:08Z

    fix(Scope): don't clear the phase when an exception is thrown from asyncQueue or watch
    
    If we clear it here, then any other watch or async task could start a new digest.

commit ece6ef479c741f17fc217d743cad64c516dbed27
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-03T23:00:25Z

    perf($parse): optimize filter implementation
    
    - generate less garbage
    - optimize argument collection
    - use call instead of apply for no arg case (2x boost)

commit f7fde04160c977ccaf89ebe4ef6bc66900616a87
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-03T00:46:54Z

    style($parse): small readability improvements

commit 472019fb321f9273f5c347458adc370745397801
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-02T06:44:37Z

    chore($parse): name anonymous functions for better debugging

commit a17578ad3db5d1375aec1d601055ab718eeafd10
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-01T23:10:09Z

    perf($parse): speed up fn invocation for no args case

commit cc16340e88b3fccf604fcfa3809d27c7cb98ef88
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-01T22:55:15Z

    refactor($parse): small readability improvements

commit fecfc5b09feb7e4079364013b0beb6bf204ade2a
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-01T22:48:41Z

    perf($parse): speed up fn invocation by optimizing arg collection
    
    8-15% improvement for depending on the number of args

commit 6f5fc557ad47184571942a7f0753af1b8f30c739
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-13T23:02:21Z

    refactor(jqLite): simplify jqLiteAddNodes when multiple nodes are being added
    
    This branch is not as hot as the single node branch and the slice that we need for old webkit/phantom makes for loop preferable.
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 0d608d041f37a659d8d8ba7a9b688e132587035d
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-13T07:16:33Z

    refactor($compile): automatically append end comment nodes to all element-transclusion templates
    
    Previously we would do it manually in all of our structural directives.
    
    BREAKING CHANGE: element-transcluded directives now have an extra comment automatically appended to their cloned DOM
    
    This comment is usually needed to keep track the end boundary in the event child directives modify the root node(s).
    If not used for this purpose it can be safely ignored.
warning (5,100): Lines 3, 5 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit b5714ce1dfca743733e84431161fc888fdcad24a
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-13T06:46:25Z

    refactor(ngRepeat): simplify previousNode boundary calculation
    
    the previousNode was almost always correct except when we added a new block in which case incorrectly
    assigned the cloned collection to the variable instead of the end comment node.
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 27d4a4f0cad3abdff4a1df9c7314b4adb7eeb2c9
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-13T06:43:59Z

    chore(ngRepeat): improve inline comments

commit 5cec4612c49dc729df2b82f5f8c0d60b6e9f60d5
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-13T05:16:50Z

    chore(ngRepeat): fix typo in a comment

commit 08eb05583bf39c63fef43b4faf29c61360699c81
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-13T05:12:53Z

    perf(ngRepeat): simplify code and remove duplicate array.length access
    
    minimal perf gain (~2ms)

commit f8f7a1df34560222cb5d2e18d4be996f5553815a
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-13T04:37:50Z

    perf(jqLite): simplify jqLiteDealoc
    
    while querySelectorAll is much more expensive than getElementsByTagName on elements with
    both many and few children, cloning the live node list returned by getElementsByTagName
    makes it as expensive as querySelectorAll (we need to clone because we need the node list
    not to change while we iterate over it).
    
    the childNodes and childNodes.length check is as expensive as querySelectorAll on a node
    without any children, so it only makes the whole lookup 2x as slow, so I'm removing it.

commit b5f7970be5950580bde4de0002a578daf3ae3aac
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-13T00:00:50Z

    perf($compile): don't register $destroy callbacks on element-transcluded nodes
    
    This is a major perf win in the large table benchmark (~100ms or 9).
    
    This cleanup is needed only for regular transclusion because only then the DOM hierarchy doesn't match scope hierarchy
    (transcluded scope is a child of the parent scope and not a child of the isolate scope)
    
    We should consider refactoring this further for the case of regular transclusion
    and consider using scope events instead.
warning (5,100): Lines 3 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit d05f27e274c41c33eebf4fe8035715d3f6596069
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-12T19:34:21Z

    perf(jqLite): optimize event handler

commit b0571517c5db009084f93fc70927a16b4ba01d20
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-17T05:59:12Z

    refactor(isArray): use Array.isArray exclusively
    
    IE9 supports Array.isArray so we don't need a polyfill any more.

commit c093c43b1f16faa9402b1d325d5a34d8c7ccc12c
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-08-15T12:25:26Z

    docs(orderBy): clarify expression usage in a predicate
    
    Closes #8592

commit e1c85d1f98e63f3a029cca71e8001b7d4ecb4c3e
Author: Tom Kadwill <tomkadwill@gmail.com>
Date:   2014-08-15T12:42:22Z

    docs(tutorial/index): improve wording
    
    Removed repetition of 'machine' and 'local machine'.
    I think this change makes the sentence more concise

commit 5feb9ab0f8033118ef23cc1f5a4bfa6dea6d4f65
Author: Ciro Nunes <ciroanunes@gmail.com>
Date:   2014-08-17T03:51:38Z

    docs($compile): change restrict's defaults to EA
    
    restrict defaults are EA let's update the docs

commit 22bece731148443d423f71a2fa8364012073866d
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-08-18T17:51:21Z

    test(benchmark): add jQuery no-op script to large table benchmark

commit 65ec0ab70a506b4b52fadecf444a7146d8d425e8
Author: Jeff Sheets <jeffsheets@gmail.com>
Date:   2014-08-18T16:19:42Z

    docs($http): correct link to "salt (cryptography)" wikipedia article
    
    Closes #8654

commit 6133c6321428c1c71b37ce5b543b4abf0080ab3b
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-07-13T02:06:33Z

    docs(misc/contribute): fix syntax highlighting of URLS
    
    Closes #8168
    Closes #8169

commit 187b1b8ef45babd86afa853dc9321cd23160096e
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-17T20:41:18Z

    perf(jqLite): only take str.split() path when needed
    
    bda673f8e785f299407c8c45887f37448a0f0192 changed code to only use `str.split()` when necessary,
    but the result was that `str.split()` would always be taken unless ' ' was the first character
    in the string, negating the effectiveness of the perf fix.
    
    Closes #8648

commit b24e38142787541d9f4670d1c618aa405b76cfc9
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-17T05:32:35Z

    style(shallowCopy): use common for loop style

commit e3f26b5a6b3f181c9608214172bcd341ddad9254
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-17T05:29:00Z

    style(jqLite): use the common for loop code style

commit c1cb341c8770c7b1a1dbdc4ce19b8115b1182298
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-12T18:43:50Z

    refactor($compile): simplify controllersBoundTransclude check
    
    no measurable perf difference, but the code more simple and minifies better

commit 0605e612e13fa94b073d1ddb96f70209af293e44
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-12T16:25:10Z

    chore(angular.suffix): fix typo

commit 645625cf349a4be57691a7bf418b2386b4c1a53d
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-12T04:06:52Z

    perf($compile): refactor publicLinkFn to simplify the code and use 'for in' loop

commit e822e9061c2a605649d91abbd641f757e2829275
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-12T02:08:55Z

    perf(Scope): optimize $watchCollection when used for watching objects
    
    Since we control the oldValue, we don't need to worry about proto-inhereted properties which means we can use
    'for in' and skip hasOwnProperty checks.
    
    http://jsperf.com/for-in-vs-object-keys2
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 301463a2e249011d7cb696c6cf34254f8317a706
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-12T01:53:08Z

    perf(Scope): don't use forEach in
    
    doesn't make any significant impact on our current benchmarks because we don't have benchmarks with
    many scope events, but this is a straightforward change worth doing

commit 7d96ab0d132d923ec3e3a212aaf9d79f1d4a02de
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-12T01:24:42Z

    perf(Scope): watchCollection optimization
    
    tiny ~4ms improvement and code that minifies better

commit 0a738ce1760f38efe45e79aa133442be09b56803
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-12T01:05:45Z

    perf(ngBind): bypass jquery/jqlite when setting text

commit d208ba254442649d35f96c76bcd9e47326ec59f3
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-11T18:26:53Z

    perf(isObject): use strict comparison
    
    this is a micro-optimization based on http://jsperf.com/isobject4
    
    no significant improvement in macro-benchmarks, but since it makes the code better it makes
    sense making this change.

commit de3f238764ced90f4d5dccd1c0715e5fb8f8c307
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-17T05:00:10Z

    chore(test): rename getBlockElements to getBlockNodes in .jshintrc for tests

commit d302ea0cfade2787d7cc500398b7dcd3e4eff945
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-10T14:46:27Z

    perf($parse): use no-proto maps as caches and avoid hasOwnProperty checks

commit a09fa356416c033a52666f3becf00524ecff3a03
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-10T14:08:57Z

    perf(Scope): exit $broadcast early if nobody is listening for the given event

commit 36e35b2cb17c5ff7c43746d9ac0a259f77ff494e
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-10T13:29:17Z

    perf(ngRepeat): optimize marking of nodes that are being removed via an animation

commit 13d113c522f124b91a1fd8606c22bbd399abf121
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-10T13:14:16Z

    perf(ngRepeat): use no-proto objects for blockMaps

commit bdd853cb83839eef9901af164293611eaa23ee2c
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-10T12:21:04Z

    perf(ngRepeat): move work to compile fn
    
    this has impact only on nested repeaters where the number of columns is significant

commit e58d65a520cfbc630cbfbc248479416777ca16b2
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-10T12:01:44Z

    perf(ngRepeat): move updateScope fn to factory and reuse it for all repeaters

commit fbd48845e0e88e9935f82fe4c9f686ad78b5d924
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-10T11:17:36Z

    perf(ngRepeat): clone boundary comment nodes
    
    http://jsperf.com/clone-vs-createcomment
    
    most of the improvement comes from not reconcatinating the strings

commit abb17cce8b459e4646d1c2a2428b691c3d95fb4c
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-10T08:06:26Z

    perf(jqLite): optimize off()
    
    'for in' is much faster than Object.keys() and since the events object is ours, we know
    that we don't need to worry about prototypically inherited properties so we can skip
    expensive hasOwnProperty check.
    
    http://jsperf.com/for-in-vs-object-keys2

commit 3e0a2e1f3367a5b4ae7d8de6cff559f522aacfba
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-10T07:55:03Z

    perf($compile): clone the nodeList during linking only if necessary

commit 503dcb0281e3cd03a1506214459dc743fe6dd928
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-10T01:30:11Z

    style(jqLite): rename onFn to jqLiteOn

commit bf2e238418af8e79b492661b9e348622e47bf105
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T21:17:00Z

    refactor(jqLite): clean up jqLiteRemoveData fn

commit 8b77161702601e0029a3a29f491f8dbd5946ffb8
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T20:39:53Z

    refactor(Scope): remove useless compileToFn helper fn

commit 50e16a67bb08202dacbc7df8e6414d9dd48a0f3d
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T20:38:41Z

    refactor(Scope): rename $$childScopeClass to ChildClass to simplify debugging/profiling

commit b9b1aa7797df4a36c902c44e165d6cbcdcaea1c5
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T20:33:34Z

    refactor($parse): simplify addInterceptor fn

commit a1341223c084c8188671bb8d6ea1608490b66f9f
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T20:32:41Z

    perf($parse): trim expression only if string

commit 99d70af11cbca257561e461b795ebbf3a86fa293
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T20:30:43Z

    style($parse): rename variables in generated code so that code is more readable

commit 6acea1152f72a4026583897c67bea2839bc9e89e
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T20:29:55Z

    fix($parse): remove unused variable declaration in generated getters

commit 33ab57948c1ac86225392447afe5778af84b1617
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T20:27:55Z

    style(ngRepeat): fix indentation

commit 31ed0af74b0081906415dcefe5610e1217cc0c48
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T20:24:36Z

    perf($compile): delay object initialization in nodeLinkFn

commit 13112710e62209861886b96ffc2052fc249f65ff
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T20:06:13Z

    refactor: remove unused variables

commit 54fa16e45d8769ce6708a28388326db0eea53c7e
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T19:58:52Z

    perf: speed up shallowCopy and special case Attributes cloning
    
    `for in` is much faster than `Object.keys()` but `for in` includes properties from the prototype.
    
    http://jsperf.com/for-in-vs-object-keys2
    
    All the uses of shallowCopy don't deal with objects with heavy prototypes, except for Attributes instances
    in $compile.
    
    For this reason it's better to special-case Attributes constructor and make it do it's own shallow copy.
    This cleans up the Attribute/$compile code as well.
warning (7,100): Lines 5, 8 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit fb00210cb615d5ae92ff5e0f2403c2f30065eb82
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T19:04:56Z

    refactor(shallowCopy): microoptimization

commit fafbd494907a8c068d79415b7ba8f42f283be521
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T18:46:21Z

    perf(jqLite): microoptimization in chaining fn
    
    note: no siginificant difference observed in macrobenchmarks, so this is just to make
    me feel better :)

commit bda673f8e785f299407c8c45887f37448a0f0192
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T18:28:17Z

    perf(jqLite): don't use String#split in on() unless we need it

commit b678f314f10508da534418d69d02729e29e9975f
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T18:27:24Z

    refactor(jqLite): don't look up the entry needlessly

commit 550965f11142ceb46c0daa7a836a54fc18d3ea18
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T18:25:48Z

    style(jqLite): remove MiskoCode(tm)

commit 443b521e22f9ec7009b913a2fe78caee0a515e87
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T18:09:14Z

    perf(jqLite): don't check isString many times in constructor
    
    Note: no significant perf gain in Chrome

commit e6a9f9e1302c1bb8ac75b2e2b5fa9fc617862f7f
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T18:08:07Z

    refactor: simplify trim fn now that IE9 has String#trim

commit 441ab5235ce394b93ff3e5f36f392f3ff21dbe58
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T18:06:59Z

    refactor: rename getBlockElements to more correct getBlockNodes

commit 6b7b40af74d9ac19260b692a59d35b7f13a1206e
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T05:47:02Z

    style(ngBind): name anonymous link fn to ease debugging/profiling

commit edc586f911b0b5bd1c6471b417add4d2e1820758
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T05:43:04Z

    refactor(ngBindHtml): improve readability of the code

commit c7393093ffd55bc86c33f8b3a2fc51c6ce44c6a8
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T05:36:01Z

    refactor(ngRepeat): name anonymous transclude callback for better debugging

commit b493c62f6b3e4288f5dee7c8b5952e088c2e3329
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-08T05:15:17Z

    perf(jqLite): optimize jqLiteAcceptsData method
    
    This doesn't show up too high in profiles, but this code is cleaner anyway

commit 35134a0e237d193cd7d3995dacfdc6bf3e92635e
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T08:09:37Z

    perf($compile): optimize nodeLinkFn
    
    Functions with try/catch block can't be optimized, so we can
    move the try/catch block into a tiny fn and make it possible for the
    complex nodeLinkFn to get optimized.

commit 8d933bf99520fe3936e33d3ee28fd37e574b99de
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T08:07:42Z

    perf(jqLite): optimize append() and after()

commit 6251751ad7bc2f3621db538edb5a9d7313a4ce6d
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T06:32:03Z

    perf(jqLite): don't register DOM listener for $destroy event
    
    This even is fired purely within jqLite/jQuery so it doesn't make sense to register DOM listener here.
    
    6% improvement in large table benchmark for both creation and destruction
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 8f10dca300c7bcc55ff1613326b84b9c460ca7c2
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T05:23:55Z

    refactor(jqLite): remove legacy code to support IE8 and older

commit 566f1015d27118d259e0886910d6b73b3cb0eb10
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T04:39:17Z

    perf(jqLite): optimize event listener registration

commit 274e9c4ddfd64138d39fcf84047aabc3ccde2f0b
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T04:02:55Z

    perf($compile): optimize publicLinkFn

commit e9cd6dc055cb7bd80ae9232d8985b2bc3999135e
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T04:01:41Z

    perf(jqLite): improve createEventHandler method by switching from forEach to for loop

commit 960a8410515b2d7d461d7c95e8a2ca3d75129087
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T03:16:06Z

    perf(jqLite): don't use forEach in #off
    
    off() is called on each element removal, so we want to make it as fast as possible

commit 01b10d7a24b371e667dfd5b081e98a690b0fc426
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T03:14:15Z

    refactor(jqLite): remove code duplication

commit 2a5dbbdc52c56bb738d846a63b29098783e5b389
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T03:13:15Z

    refactor(jqLite): don't recreate mouse event map

commit 6c4d601ff610cb02943cd06a9696e41424b4eee5
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T03:07:48Z

    refactor(jqLite): drop Node.contains polyfill
    
    Node.contains is supported on IE5+ and all the other browsers we care about.

commit d1536e7c8bf60549096138d08953a43190c7b1a6
Author: Igor Minar <igor@angularjs.org>
Date:   2014-08-05T03:05:55Z

    perf(jqLite): don't recreate the Node.contains polyfill

commit a19131494c7661d8dee04aa9a422c1f171f249e0
Author: Ken Sheedlo <ken.sheedlo@rackspace.com>
Date:   2014-08-15T23:57:15Z

    style($rootScope): add semicolon for jshint

commit a353ed834ce529c3b4ccb8d1ea4e5b32c6415ff4
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-08-15T18:25:05Z

    refactor(perf): migration event delegation benchmark to benchpress

commit bf0e83732aa02c7aa08d0ccdf122116235fcfa11
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-08-14T18:33:58Z

    fix($watchGroup): call listener once when the watchExpressions array is empty

commit 0554c1aae49a81691154a77e70b602b0f24dca81
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-30T18:39:37Z

    chore(Scope): remove deregisterNotifier feature for $watch
    
    We no longer have a need for this feature that was added to primarily support
    $watchGroup (see previous commit).
    
    BREAKING CHANGE: deregisterNotifier callback for $watch is no longer available
    
    This api was available only in the last few 1.3 beta versions and is not
    very useful for applications, so we don't expect that anyone will be affected
    by this change.

commit 3f0e642eefcbbb315839c4456ba6ac029a7b8a20
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-29T17:46:00Z

    perf(Scope): use remove the need for the extra watch in $watchGroup
    
    Instead of using a counter and an extra watch, just schedule the reaction function via .
    
    This gives us the same/similar ordering and coalecsing of updates as counter without the extra
    overhead. Also the code is easier to read.
    
    Since interpolation uses watchGroup, this change additionally improves performance of interpolation.
    
    In large table benchmark digest cost went down by 15-20% for interpolation.
    
    Closes #8396

commit 1a05daf5dc67813528afdb88086766dc22b6c0df
Author: J. Bruni <contato@jbruni.com.br>
Date:   2013-12-18T04:22:53Z

    feat(jqLite): implement the `detach` method
    
    Closes #5461

commit b9389b26ba2cf6aa70372fa32a7b28c62d174bf5
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-08-05T12:43:06Z

    fix(jQuery): cooperate with other libraries monkey-patching jQuery.cleanData
    
    Some libraries (like jQuery UI) patch jQuery.cleanData as well. This commit
    makes Angular work correctly even if such external patching was done after
    the Angular one.
    
    Fixes #8471

commit 6bdaa4bc213805a58f51e9f5285dfe03bb06ddc3
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-08-14T06:00:00Z

    feat(benchpress): configure benchpress grunt task

commit bfd311174d8a841c6896120af873c7db116afd6d
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-08-13T23:42:27Z

    docs(benchpress): add readme with instructions on using benchpress

commit 1229334fbd8c778e95785d6a5e5589099ce655f7
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-08-13T00:47:47Z

    perf(benchpress): add benchpress node module and port over large table test

commit 77a1acc7fcad7a8a7d0376b33d38a8977372cfe2
Author: Jack Wearden <jack@jackwearden.co.uk>
Date:   2014-07-26T23:34:02Z

    feat(ngRoute): add method for changing url params
    
    Add a $route#updateParams method for changing the current route
    parameters without having to build a URL and call $location#path.
    Useful for apps with a structure involving programmatically moving
    between pages on the current route, but with different :param
    values.
    
    Properties in the object passed to $route.updateParams() will be
    added to the location as queryParams if not contained within the
    route's path definition.

commit 56bd0378bf06f49bb5980fb882d2af37bdbefbc1
Author: Namolovan Nicolae <nicolae.namolovan@gmail.com>
Date:   2014-08-13T13:32:39Z

    docs(guide/e2e-testing): correct link to protractor's getting started
    
    angular/protractor@fcd973b#diff-f3b56000093113bd3bfb6c9c05e7e945 splits the overview doc into
    multiple files, and removes overview.md from the repository entirely, making the current link a 404.
    
    This CL points the link to the new getting-started document rather than the overview, and avoids
    linking to a missing document.
    
    Closes #8595

commit 76e57a764f8284c0aacda6a6ee6351f5ed51e394
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-08-12T15:47:17Z

    chore(doc-gen): move e2e tests into docs folder
    
    These tests didn't really fit in the test folder as the docs app is mostly
    a separate entity from the AngularJS codebase.

commit b33716f42a7d0e6d104fd5552dff6e5795174895
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-12T16:57:09Z

    docs(CHANGELOG.md): add changelog for v1.3.0-beta.18 and v1.2.22
    
    Closes #8581

commit 2d678f1d0a3714fdd49e582b92787312af129947
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2013-12-16T18:02:25Z

    feat($parse): allow for assignments in ternary operator branches
    
    Closes #8512
    Closes #8484
    CLoses #5434

commit 01d81cdab3dbbcb8b4204769eb5272096eb0837f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-08-08T13:10:03Z

    fix(jqLite): allow `triggerHandler()` to accept custom event
    
    In some scenarios you want to be able to specify properties on the event
    that is passed to the event handler. JQuery does this by overloading the
    first parameter (`eventName`). If it is an object with a `type` property
    then we assume that it must be a custom event.
    
    In this case the custom event must provide the `type` property which is
    the name of the event to be triggered.  `triggerHandler` will continue to
    provide dummy default functions for `preventDefault()`, `isDefaultPrevented()`
    and `stopPropagation()` but you may override these with your own versions
    in your custom object if you wish.
    
    In addition the commit provides some performance and memory usage
    improvements by only creating objects and doing work that is necessary.
    
    This commit also renames the parameters inline with jQuery.
    
    Closes #8469

commit 37ba3b94936ed7381ec2fbe56b3382e7c607938e
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-08-10T19:06:50Z

    test(docsAppE2E): check that param defaults are shown in docs
    
    Closes https://github.com/angular/dgeni-packages/pull/58

commit 33a815d557f9090d14f97d633d7037040934d17f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-08-10T19:04:57Z

    test(docsAppE2E): tighten CSS selector to only find one element

commit d09e3e923e0c2d0fba799c09fe7d4ac7622dfbc3
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-08-10T16:42:06Z

    chore(package.json): update to dgeni-packages 0.9.7

commit 5038bf79c6c8251d7449d887b44a4321e619c534
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-10T06:58:09Z

    fix($compile): make '='-bindings NaN-aware
    
    Update parent and child scopes correctly when a '='-binding changes from a NaN value.
    
    TBR by angular-core
    
    Closes #8553
    Closes #8554

commit e4e7e940f6bc69de40a37cf07bae6eedd13c1308
Author: Eddie Hedges <eddiehedges@gmail.com>
Date:   2014-08-09T14:33:49Z

    docs(guide): correct links to unit testing guides
    
    Closes #8548

commit a001a417d5c12bad0fa09c88e045622b95239e2f
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-08-08T21:52:40Z

    fix(Scope): add deregisterNotifier to oneTimeLiteralWatch signature
    
    A reverted commit removed deregisterNotifier from the arguments that would be passed
    to a watcherFn.

commit 1b6a107a54477053c4fef2b081260f6aa5f22a16
Author: Derrick Mar <derrickmar1215@berkeley.edu>
Date:   2014-08-08T04:31:45Z

    docs(tutorial/step-10): add mock image data to spec
    
    Closes #8468
    Closes #8535

commit 8c98d6a63713856309c61e30f47d6237eb5b1604
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-08T19:31:50Z

    docs(http): don't use locale-specific uri for MDN link

commit acad09efa615d093da4922c181207ef814ee3ad4
Author: Joey Yang <joey@joeyyang.com>
Date:   2014-06-16T22:03:42Z

    docs($http): fix broken markdown link in withCredentials description
    
    Markdown typo in $http config documentation
    
    Closes #7859

commit 7df7d1a9bc9362fea657fbeb95bc9ff53740062d
Author: James Kleeh <jjkleeh@ysu.edu>
Date:   2014-08-07T13:19:01Z

    docs(guide/directive): explain how to require multiple controllers
    
    Closes #8524

commit fcd76d27e5459d5cf42d04cd60c78e78bd323bd9
Author: sixin210 <sixin210@hotmail.com>
Date:   2014-08-05T21:18:57Z

    docs(guide/concepts): add min to numerical inputs
    
    Closes #8495

commit a390612d15951e5f392a49535d7e7c271aea2027
Author: cexbrayat <cedric@ninja-squad.com>
Date:   2014-08-04T15:28:03Z

    docs(guide/controller): remove duplicate -Controller suffix
    
    Closes #8482

commit 1bb4e87dd6a0b3a3a66b72faf5056d3f47caf52b
Author: Jeff H. Parrish <jeffhparrish@gmail.com>
Date:   2014-08-06T13:19:00Z

    docs($resource): fix incorrect comment example for userId
    
    Closes #8507

commit 60c13a17a776e79c4b8ebf2d15dc0a4aef15d9a9
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-08-05T06:14:04Z

    chore: ignore .lvimrc files

commit 7085b2bcac4a15149e2a94cf058d13f323921fd6
Author: Andrew Silluron <asilluron@users.noreply.github.com>
Date:   2014-08-04T22:39:49Z

    docs($compile): fix typo 'default' spelling
    
    Change spelling of 'defualt' to 'default'
    
    Closes #8476

commit acf38b382bae92312dcbdf6125f2a1a3842e5201
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-08-04T21:22:50Z

    docs(CHANGELOG.md): add missing breaking change from 1.3.0-beta.14
    
    Closes #8474

commit 91d5640a2cb6119207f634ecada795cea1672d84
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-08-04T10:42:52Z

    docs($compile): event handlers are not copied from the replaced node

commit fc732564640231fb59dcd7e432093c3336083653
Author: PatrickJS <github@gdi2290.com>
Date:   2014-08-03T17:31:38Z

    docs(form.js): fix ngdoc tags for `$setSubmitted`
    
    See 108a69be17df5884d026c57b2be3235c576250fe
    
    Closes #8464

commit 23bc92b17df882a907fb326320f0622717fefe7b
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-07-30T23:08:20Z

    perf($q): move Deferred and Promise methods to prototypes
    
    NOTE: Deferred doesn't get all the advantages of moving methods to the prototype,
    since the constructor binds instance methods to "this" to support unbounded execution.
    
    Closes #8300

commit 477626d846b4de65d1d5c7071e6a94361395ff42
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-07-26T13:56:15Z

    feat(ngMock): allow override of when/expect definitions
    
    Closes #5766
    Closes #8352

commit 25a476ea096b200fb4f422aaa9cd7215e2596ad3
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-31T08:31:14Z

    fix(select): ensure that at least one option has the `selected` attribute set
    
    Using `prop` to set selected is correct programmatically but accessibility
    guidelines suggest that at least on item should have the `selected` attribute
    set.
    
    Closes #8366
    Closes #8429

commit dd2a803f4f03ab629a51623c026d3e3f9dc9e91f
Author: Arturo Guzman <aguzman@redovo.ca>
Date:   2014-08-01T16:53:43Z

    perf(input): prevent additional $digest when input is already touched
    
    @kevinjamesus86 noticed that the input control would trigger a $digest
    cycle every time it was blurred, https://github.com/angular/angular.js/commit/adcc5a00bf582d2b291c18e99093bb0854f7217c#commitcomment-7129512.
    
    After the control is in a $touched state, other $digest cycles are
    unnecesary.
    
    Closes #8450
warning (4,100): Lines 2 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 7884c25643bc6c051436a25ce3680f80094b629c
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-08-02T02:02:06Z

    chore(travis): rename fetch_bundle script and make it not abort a travis build if it fails
    
    This is useful when the npm-bundle-deps server isn't running,
    when the tar never gets served (there's a default timeout on the request),
    or when the served file isn't a valid tar.

commit 52b77b6b89d6818dbde4d406febe9ec451808ea2
Author: Tobias Bosch <tbosch1009@gmail.com>
Date:   2014-07-31T13:26:10Z

    chore(perf): add event delegation benchmark

commit e98258184ab14b5a762f8815859e1edc6c12498b
Author: cexbrayat <cedric@ninja-squad.com>
Date:   2014-08-01T09:42:22Z

    docs($compile): fix title level for multiElement
    
    Closes #8444

commit 0107bfcab6e8b76e394229e3ff357c4d2d6d0eec
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-31T20:26:27Z

    docs(ngSubmit): add link to `form` docs to discourage double submission
    
    Closes #6017

commit 9e7cb3c37543008e6236bb5a2c4536df2e1e43a9
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-04-30T10:13:48Z

    feat(jQuery): upgrade to jQuery to 2.1.1
    
    The data jQuery method was re-implemented in 2.0 in a secure way. This made
    current hacky Angular solution to move data between elements via changing the
    value of the internal node[jQuery.expando] stop working. Instead, just copy the
    data from the first element to the other one.
    
    Testing cache leaks on jQuery 2.x is not possible in the same way as it's done
    in jqLite or in jQuery 1.x as there is no publicly exposed data storage. One
    way to test it would be to intercept all places where a jQuery object is created
    to save a reference to the underlaying node but there is no single place in the
    jQuery code through which all element creation passes (there are various
    shortcuts for performance reasons). Instead we rely on jqLite.cache testing
    to find potential data leaks.
    
    BREAKING CHANGE: Angular no longer supports jQuery versions below 2.1.1.

commit 41cb5885148b1088c940ae2cacf38caf82093646
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-31T18:31:33Z

    docs(faq): remove the mention of IE8

commit 1571950fe39c9e5e86a01233af1ad27dec0cf80b
Author: k-funk <k-funk@users.noreply.github.com>
Date:   2014-07-30T23:41:15Z

    docs($http): add link to `$http.path()`
    
    Closes #8424

commit 9836a2d6969afa9e3a913f73ec0e936fca1107e6
Author: Danielle <dng2551@rit.edu>
Date:   2014-07-30T13:43:51Z

    docs(ngMockE2E): remove repeated word
    
    Closes #8411

commit d2f8f25af2c078c971c7223a8894a01e0595cd20
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-30T18:39:37Z

    chore(Scope): remove deregisterNotifier feature for $watch
    
    We no longer have a need for this feature that was added to primarily support
    $watchGroup (see previous commit).
    
    BREAKING CHANGE: deregisterNotifier callback for $watch is no longer available
    
    This api was available only in the last few 1.3 beta versions and is not
    very useful for applications, so we don't expect that anyone will be affected
    by this change.

commit 28540c804a1b2e4dd3328b3caca1391c696da1ca
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-29T17:46:00Z

    perf(Scope): remove the need for the extra watch in $watchGroup
    
    Instead of using a counter and an extra watch, just schedule the reaction function via $evalAsync.
    
    This gives us the same/similar ordering and coalecsing of updates as counter without the extra
    overhead. Also the code is easier to read.
    
    Since interpolation uses watchGroup, this change additionally improves performance of interpolation.
    
    In large table benchmark digest cost went down by 15-20% for interpolation.
    
    Closes #8396

commit e329243df1bc850265ac52a1915e92f60329694c
Author: Dylan <dylan.pickel@gmail.com>
Date:   2014-07-30T19:38:17Z

    docs(input): fix small grammatical error
    
    Closes #8422

commit cdc7db3f35368a9175ed96c63f4bf56593fe1876
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-30T21:48:37Z

    fix(select): do not update selected property of an option element on digest with no change event
    
    The `render()` method was being invoked on every turn of the digest cycle,
    which was inadvertently updating the DOM even when a `change` event had
    not been triggered.
    
    This change only calls the `render()` method when `ctrl.$render()` is called,
    as part of the NgModelController` lifecycle and when the `modelValue` has
    significantly changed.
    
    Closes #8221
    Closes #7715

commit 7fdd26e6f3cb265e0e05ef70e1a5796629a14605
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-28T08:18:54Z

    test(select): add extra expectations and comments for clarity

commit 48568b49dc74038fb74b951bb7fe698875366b15
Author: Erin Altenhof-Long <ealtenhof@google.com>
Date:   2014-07-16T22:11:52Z

    test(select): add test of updating the model because of ng-change
    
    A regression #7855 was introduced by
    https://github.com/angular/angular.js/commit/dc149de9364c66b988f169f67cad39577ba43434
    This test ensures that reverting that commit fixes this regression.
    In the regression, changes to a bound model in ng-change were not propagated back to the view.
    
    Test for #7855

commit f92f52e29dd066605293da6639a42ca74685c235
Author: Erin Altenhof-Long <ealtenhof@google.com>
Date:   2014-07-16T18:43:47Z

    test(select): add test cases for selects with blank disabled options
    
    An earlier commit dc149de9364c66b988f169f67cad39577ba43434 caused an error where the first option of
    a select would be skipped over if it had a blank disabled value. These tests demonstrate that with
    that commit in place, blank disabled options are skipped in a select. When the commit is reverted,
    the correct behavior is seen that the blank disabled option is still selected in both selects
    marked with required and those that have optional choices.
    
    Relates to #7715

commit 6e8bec6c831caceaa613c2c8d4eb8d8bffc60c8e
Author: Erin Altenhof-Long <ealtenhof@google.com>
Date:   2014-07-28T16:29:42Z

    test(select): add test against updating selected property on digest with no change event
    
    Commit dc149de9364c66b988f169f67cad39577ba43434 was reverted to fix regressions #7715 and #7855.
    This commit introduced this test case and a corresponding fix for preventing the update of the
    selected property of an option element on a digest with no change event. Although the previous fix
    introduced regressions, the test covers a valid issue and should be included.

commit a00c9bca401abe5b5b0a217be82333056422c811
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-07-27T05:55:36Z

    fix(jqLite): fix regression where mutating the dom tree on a event breaks jqLite.remove
    
    Closes #8359

commit 34781f18cb75ded9ae29f4b78f5bacd079f76709
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-07-30T15:30:52Z

    fix(ngSanitize): ensure `html` is a string in htmlParser()
    
    Previously, $sanitize(nonString) would throw. Now, the type is converted to a string before any work
    is done.
    
    Closes #8417
    Closes #8416

commit 3625803349de04f175f87a22cbb608738003811a
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-07-28T16:57:11Z

    fix($location): add semicolon to whitelist of delimiters to unencode
    
    Some servers require characters within path segments to contain semicolons,
    such as `/;jsessionid=foo` in order to work correctly. RFC-3986 includes
    semicolons as acceptable sub-delimiters inside of path and query, but $location
    currently encodes semicolons. This can cause an infinite digest to occur since $location
    is comparing the internal semicolon-encoded url with the semicolon-unencoded url returned
    from window.location.href, causing Angular to believe the url is changing with each digest
    loop.
    
    This fix adds ";" to the list of characters to unencode after encoding queries or path segments.
    
    Closes #5019

commit ca0f59e677170d5af9652dfcca25738a05b24820
Author: Misha Moroshko <michael.moroshko@gmail.com>
Date:   2014-07-29T11:33:30Z

    docs(dateFilter): fix milliseconds example
    
    Closes #8389

commit 38678cb65a0aa3fdc435b8817563ef7d8d5967fe
Author: Andrew Pham <whatsup@andrewfam.com>
Date:   2014-07-29T07:07:34Z

    docs(tutorial/step-2): warn reader not to minimise browser that Karma's running on
    
    Closes #8386

commit e5c6b7017b17c947eb4dbf235065fc22f4d52b43
Author: Nathan Wiebe <nwiebe@gmail.com>
Date:   2014-07-29T15:31:14Z

    docs(tutorial): clarify sentence in step 02
    
    Separate two sentences with a period, and clarify the wording by making it less technical: "to the DOM"
    vs "to the <body> tag".
    
    Closes #8394
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 3607c9822f57b4d01b3f09a6ae4efc7168bec6c5
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-07-26T20:29:59Z

    feat(http): allow caching for JSONP requests
    
    Closes #1947
    Closes #8356

commit 90251138bd471022a49d9faeb9b737ed24e2b7c9
Author: Sergio Sanguanini <ssergio83@users.noreply.github.com>
Date:   2014-07-27T07:57:13Z

    style(AngularPublic): add whitespace to jshint block
    
    Closes #8360

commit c03ad249033e701f3ad7aa358102e1cb87f5025c
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-07-08T21:54:44Z

    fix($parse): correctly assign expressions who's path is undefined and that use brackets notation
    
    Closes #8039

commit ccc3255fea11cbdee0d45d301a2fc13fa899228e
Author: Andrew Farrell <afarrell@mit.edu>
Date:   2014-07-26T15:21:38Z

    docs(tutorial): explain how to modify the port or ip served by `npm start`
    
    A developer working on a remote server will want to change the IP
    address which npm start serves on. A developer working on a machine
    which is already using port 8000 will want to change the port.
    
    See https://github.com/angular/angular-phonecat/pull/191

commit 583f37df5e9c2a31af5bcc7eafb6ac315be35dae
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-26T09:58:25Z

    docs(ngChange): clarify when the ngChange expression is evaluated
    
    Closes  #7866

commit 2e0a4e385ced10eff8b914dedb59ad4b8a5f3a5a
Author: Pawel Kozlowski <pkozlowski.opensource@gmail.com>
Date:   2014-07-20T12:54:39Z

    docs(Scope): clarify naming in the $watch example
    
    Fixes #8254
    Closes #8271

commit 1f533ad4856e8500da1a621ac1cb4ba06798e114
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-07-25T21:51:47Z

    chore(ci): pin sauce connect to v4.3

commit 46f755a0bcf435e2df915f9ae041c4f9d38837fe
Author: Ivan Alvarez <ivan.alvarez.r@gmail.com>
Date:   2014-06-12T20:45:20Z

    docs(tutorial): update step_03.ngdoc
    
    1) The original document is not clear to a new developer in where to place the code.
    2) The query.clear() statement to clear the query before the second test is missing in the original document.
    3) Refactored to use the query and phoneList variables in both tests, so its easier to read and understand.
    
    Closes #7815
warning (4,100): Lines 2, 3 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 0daaab0341ec20ddaed44e430847197bdc906668
Author: Mitch Robb <olordhux@gmail.com>
Date:   2014-07-25T18:53:15Z

    docs(tutorial): update step7 ngdoc to fix grammar
    
    This line was missing an 'as'
    
    Previous:
    We also have to add the modules dependencies of our app. By listing these two modules as dependencies of `phonecatApp`, ...
    
    New:
    We also have to add the modules *as* dependencies of our app.
    
    Closes #8345
warning (6,100): Lines 4 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit f684c211453411f831d8daf97f560cdb07e34783
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-07-25T17:11:55Z

    docs(changelog): release notes for 1.3.0-beta.17 and 1.2.21

commit 86340a59bf9eb7bdfc4f99000cecf628cd10d9c8
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-07-25T12:31:56Z

    fix(angular.copy): clone regexp flags correctly
    
    Closes #5781
    Closes #8337

commit c03b9e5ec4153078923347d53cbd0d7dfc4e2212
Author: chirag <jain_chirag04@yahoo.com>
Date:   2014-07-25T09:20:24Z

    style(Angular.js): remove unused variables
    
    Closes #8331

commit 683d722233ea567816e58d7dd01ed39a3fbe3b72
Author: dbwhddn10 <dbwhddn10@gmail.com>
Date:   2014-07-24T15:46:44Z

    docs($rootScope): correct the $watch `listener` parameter description
    
    Closes #8322

commit fefb7eda40c0f0b5208eef317303d84eeacc7831
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-25T13:35:36Z

    docs(tutorial/step-2): note that ng-app now needs a module name
    
    Closes #7655

commit 37117ab53ad23b62e5edfc8780a5efec4f3af361
Author: TheMrSteve <sthomas1@gosargon.com>
Date:   2014-04-17T00:59:46Z

    docs(tutorial/step-3): note that the server needs to be running before running Protractor
    
    Closes #7142

commit 11f5aeeee952a395edaf54e3277674f211a82fc7
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-24T15:20:21Z

    feat($compile): change directive's restrict setting to default to EA (element/attribute)
    
    Previously we defaulted just to A because of IE8 which had a hard time with applying css styles to HTMLUnknownElements.
    
    This is no longer the case with IE9, so we should make restrict default to EA. Doing so will make it easier to create
    components and avoid matching errors when creating new directives
    
    BREAKING CHANGE: directives now match elements by default unless specific restriction rules are set via `restrict` property.
    
    This means that if a directive 'myFoo' previously didn't specify matching restrictrion, it will now match both the attribute
    and element form.
    
    Before:
    
     <div my-foo></div> <---- my-foo attribute matched the directive
     <my-foo></my-foo>  <---- no match
    
    After:
    
     <div my-foo></div> <---- my-foo attribute matched the directive
     <my-foo></my-foo>  <---- my-foo element matched the directive
    
    It is not expected that this will be a problem in practice because of widespread use of prefixes that make "<my-foo>" like
    elements unlikely.
    
    Closes #8321
warning (3,100): There are 5 lines in the commit body that are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 925b2080a0341d9348feeb4f492957a2e2c80082
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-07-24T21:20:31Z

    fix(docs): change plnkr form to open in same window
    
    Form previously posted to target="_blank", but pop-up blockers were causing this to not work.
    If a user chose to bypass pop-up blocker one time and click the link, they would arrive at
    a new default plnkr, not a plnkr with the desired template.
    
    This fix removes the _blank target, causing the plnkr to open in the current window/tab.

commit 8a27abae896de3c4d94c407e8bb381e099d2d7f7
Author: Chris Chua <chris@thousandeyes.com>
Date:   2014-01-25T19:43:16Z

    fix(jqLite): triggerHandler support unbind self
    
    Fixes .one if the event is invoked from triggerHandler.
    
    Closes #5984

commit f3a763fd2edd8a37b80c79a5aaa1444460cd2df7
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-07-03T18:09:31Z

    feat($q): add streamlined ES6-style interface for using $q
    
    This potentially helps lead the way towards a more performant fly-weight implementation, as discussed
    earlier in the year. Using a constructor means we can put things in the prototype chain, and essentially
    treat $q as a Promise class, and reuse methods as appropriate.
    
    Short of that, I feel this style is slightly more convenient and streamlined, compared with the older
    API.
    
    Closes #8311
    Closes #6427 (I know it's not really the solution asked for in #6427, sorry!)
warning (3,100): Lines 1, 2, 5 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit c54228fbe9d42d8a3a159bf84dd1d2e99b259ece
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-24T14:40:05Z

    perf($parse): don't use reflective calls in generated functions
    
    Chrome and FF are smart enough to notice that the key is is a string literal, so this change doesn't
    make a difference there. Safari gets a boost. I haven't tested IE, but it can't cause harm there. :)
    
    http://jsperf.com/fn-dereferencing

commit 99a2f0aba7d4c9a100e929d2150b0d933f79f7f2
Author: Patrick Hallisey <hallipr@gmail.com>
Date:   2014-04-15T02:14:30Z

    docs($resource): note methods list is non-exhaustive
    
    The existing documentation for custom action methods implies that only a small
    list of upper case methods can be used for custom $resource actions.

commit 469ea3384ad48ca4765af807c0f41201edb527f9
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-04-03T23:26:17Z

    fix(ngHref): remove attribute when empty value instead of ignoring
    
    Closes #2755

commit 1a2ed705d47250e4242a864d1d6dd3e30de2c978
Author: Diego Plentz <diego@plentz.org>
Date:   2014-04-25T00:04:05Z

    docs(guide/concepts): update example
    
    The "A first example: Data binding" section it implies that the `required` directive is
    doing something, but it isn't.
    
    I just removed the parts the refer to the required directive to avoid confusion.

commit d0de0ce557c7f871ddc73f41dba0157b86048438
Author: Karl Yang <yangshuan45@gmail.com>
Date:   2014-07-23T05:52:05Z

    docs(tutorial): remove index.html from app url

commit 88765d581dbadc2b3c945e0dd26abf8e6696df5a
Author: Chad Smith <chadsmith729@gmail.com>
Date:   2014-07-23T13:42:53Z

    docs(guide): remove redundancy in providers guide
    
    Highlighted the Best Practices section, and took the styling from the Services doc.
    Also removed some superfluous wording that was in the "Provider Recipe"

commit d1df21e45e61f79936208486fd6b03250daa691e
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-07-22T22:15:59Z

    refactor(Angular): add isPromiseLike helper function
    
    This can be used internally to remove the repeating pattern of `obj && obj.then`. For now, I don't see a good reason to expose this in angular's public interface.
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 4d875faa22f9f4e6e434ee14afa2d8dea2cd8692
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-07-22T19:04:51Z

    chore(e2e): protractor version bump to 1.0

commit 289b6b4dacbe8904a05f604cabbfad34c9158997
Author: hanstest <hanstest@163.com>
Date:   2014-07-22T13:49:42Z

    docs(guide/directive): fix formatting

commit c4c83ef75606cb06af53b6415fceb1f486e4c43e
Author: dbwhddn10 <dbwhddn10@gmail.com>
Date:   2014-07-22T11:09:38Z

    docs($interpolate): fix example
    
    Closes #8276

commit 38ad144c33cfce58af25619a878cda617e85bb3f
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-22T16:53:35Z

    docs(guide/$location): fix up example protractor tests
    
    Closes #8255

commit e0adb9c452e172295209f785b62472688225fffb
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-07-02T10:36:35Z

    feat(ngRepeat): provide support for aliasing filtered repeater results as a scope member
    
    ngRepeat can now alias the snapshot of the list of items evaluated after all filters have
    been applied as a property on the scope. Prior to this fix, when a filter is applied on a
    repeater, there is no way to trigger an event when the repeater renders zero results.
    
    Closes #5919
    Closes #8046
    Closes #8282

commit eff00ea98cf6aebc73fa95c01384ba7c4ee6cb2b
Author: Shane Keller <skeller88@gmail.com>
Date:   2014-07-10T20:56:06Z

    docs(guide/scope): add missing period

commit 92a10d843e4d1d1a623c91af8e7f56c014ff9271
Author: Jason Hamm <jasonhamm.me@gmail.com>
Date:   2014-07-09T15:51:49Z

    docs(guide/bootstrap): fix example

commit 3b158aab224242d36f3fa0db41303610a80a91f9
Author: Jesse Palmer <jesselpalmer@gmail.com>
Date:   2014-07-13T04:27:12Z

    docs(misc/faq): minor formatting fixes

commit a54d4600b3a7b25bc99c7d3167d3d295c2ad4a4d
Author: Trey Hunner <trey@treyhunner.com>
Date:   2014-07-21T07:45:27Z

    style: fix whitespace issues
    
    Closes #8277

commit b5f0721e3dc76eb3fb507d93389dc75531821300
Author: Nick Van Dyck <vandyck.nick@outlook.com>
Date:   2014-07-15T11:12:44Z

    docs(guide/concepts): use protocol relative URL
    
    When accessing the docs from https, the "Accessing the backend example fails
    because it contains a hard coded protocol. By making the URL protocol relative,
    the example should work over http and https.

commit f6f469e9090ee6cee2a4079b6573d38836661f70
Author: Trey Hunner <trey@treyhunner.com>
Date:   2014-07-21T08:07:19Z

    chore(.editorconfig): add .editorconfig file
    
    Closes #8278

commit 0209b2e3b2496e865f188c222735612cd7104283
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-18T22:44:08Z

    style($http): fix indentation

commit 55c6ee39e3650a05f0fe35bd3005c5f3712a0f39
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-21T20:01:01Z

    chore(package): update dgeni-package to v0.9.6
    
    This version supports `@packageName` tag that will allow us to fix the docs
    for ngMock and ngMockE2E

commit c94329a891a1c082567c490ccf58ba8592b464ad
Author: xi <tobias.bengfort@gmx.net>
Date:   2014-06-11T13:27:08Z

    docs(ngBind): fix wording
    
    You can not change the use of `{{}}`/`ngBind` based on the time when it is used.
    So this should be "if".
    
    Closes #7786

commit 3d0dcf68c1734b470cfed248b7f04a9bbef70f98
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-07-15T18:53:27Z

    chore(travis): get npm dependencies from npm-bundle-deps
    
    npm-bundle-deps has been rewritten to be more robust

commit aa7dbf0cf74f80665cbe1d95bb3ebc3bcd3e3811
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-18T20:49:43Z

    docs(indexPage): move latest versions to the top
    
    Closes #7513

commit bd2fb3d9c0012c7d47bfebbfb554350f99b557ce
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-18T19:02:06Z

    docs(changelog): release notes for 1.3.0-beta.16 pizza-transubstantiation

commit 903e7352c9943e4d3757dd1cff58178d4c5375d6
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-18T18:12:54Z

    perf(ngBindHtml): move addClass to the compile phase
    
    Closes #8261

commit 3f4ee1513901f55d6007e3fc3948458adf4ac656
Author: Carlo s A. Guillen <caguillen@google.com>
Date:   2014-07-17T21:47:14Z

    fix($location): handle plus character in query strings
    
    Closes #3042

commit c20d438ac9b9757331d096969a73c782c38e098a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-17T21:10:50Z

    fix(ngSwitch): interoperate with multi-element transclude directives
    
    Worked with @lgalfaso on the implementation here.
    
    Closes #8235
    Closes #8244

commit 4f32e3eef152bcaab7f7ab151fc824e71a591473
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-17T19:07:46Z

    fix(ngSwitch): use the correct transclusion scope
    
    If an ngSwitchWhen or ngSwitchDefault directive is on an element that also
    contains a transclusion directive (such as ngRepeat) the new scope should
    be the one provided by the bound transclusion function.
    
    Previously we were incorrectly creating a simple child of the main ngSwitch
    scope.
    
    BREAKING CHANGE:
    ** Directive Priority Changed ** - this commit changes the priority
    of `ngSwitchWhen` and `ngSwitchDefault` from 800 to 1200.  This makes their
    priority higher than `ngRepeat`, which allows items to be repeated on
    the switch case element reliably.
    
    In general your directives should have a lower priority than these directives
    if you want them to exist inside the case elements. If you relied on the
    priority of these directives then you should check that your code still
    operates correctly.
    
    Closes #8235

commit 81d9193ed79de469584376dd084cdc2f087d8c50
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-18T10:05:39Z

    docs(guide/module): add protractor tests

commit 9987a609d0ed5531a26f88bd6cba63800959ae58
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-18T10:05:24Z

    style(guide/module): use dot first style when chaining

commit 3ba98186b8a50f4ee2c778cef5edfa95aa8c115c
Author: Jeff Cross <middlefloor@gmail.com>
Date:   2014-07-18T01:54:03Z

    docs(input[date]): add note about lacking browser support

commit e4ba89436aa0b96f126ce2c23d0c7f7c785573fe
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-06-24T07:18:55Z

    perf(jqLite): expose the low-level jqLite.data/removeData calls
    
    - updated the internal jqLite helpers to use the low-level jqLite.data/removeData to avoid unnecessary jq wrappers and loops
    - updated $compile to use the low-level jqLite.data/removeData to avoid unnecessary jq wrappers at link time
warning (3,100): Lines 1, 2 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit a160f76ffa9544cd2ed99f24ba65b5994108f9f5
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-06-15T19:38:40Z

    perf($compile): only create jqLite object when necessary

commit d18172625af3f8e02673b9e8bf6349052685681d
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-17T19:48:06Z

    test(ngList): add protractor test to example

commit 8d18d20e316ed9d420f09f46f90027aef2940930
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-16T13:13:06Z

    feat(ngList): use ngTrim to manage whitespace handling when splitting
    
    With the removal of regular expression support `ngList` no longer supported
    splitting on newlines (and other pure whitespace splitters).
    
    This change allows the application developer to specify whether whitespace
    should be respected or trimmed by using the `ngTrim` attribute. This also
    makes `ngList` consistent with the standard use of `ngTrim` in input directives
    in general.
    
    Related To: #4344

commit c6c9d26e3487ce24ece390c26994123964f805b0
Author: Steve Purcell <steve@sanityinc.com>
Date:   2013-10-09T09:42:54Z

    fix(ngList): use custom separators for re-joining list items
    
    The separator string used to split the view value into a list for the model
    value is now used to join the list items back together again for the view value.
    
    BREAKING CHANGE:
    
    The `ngList` directive no longer supports splitting the view value
    via a regular expression. We need to be able to re-join list items back
    together and doing this when you can split with regular expressions can
    lead to inconsistent behaviour and would be much more complex to support.
    
    If your application relies upon ngList splitting with a regular expression
    then you should either try to convert the separator to a simple string or
    you can implement your own version of this directive for you application.
    
    Closes #4008
    Closes #2561
    Closes #4344

commit 7c3122007c1a3b0dee69a5caf805cf0bfd1afc17
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-17T19:31:24Z

    docs(triaging): clarify severity and frequency labels

commit eb2bab40ccbcf9ad73f8527cda478bb4142f3265
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-17T11:54:45Z

    chore(package): update to latest dgeni-packages
    
    This fixes an issue with HTML encoding HTML entities in code blocks

commit 2474173e18ba4ba0835ebed0d2259e84a7d2934b
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-07-17T05:51:27Z

    chore(ci): update protractor to 1.0.0-rc5 and increase global timeout for loading pages
    
    This should help with occasional safari page load timeouts. In a test of
    4500 page loads, the current 10 second limit caused 3 errors while a 30 second limit
    caused none.
    
    Closes #8231

commit 8cefb0b628553f6db1d3b626f10ead2c27c76a9d
Author: Josh Schreuder <josh.schreuder@dws.com.au>
Date:   2014-07-17T00:32:07Z

    docs($interval): fix missing square brackets in example
    
    Closes #8228

commit d7b3aa9ae6d03bc04734b0bf1440144ee40269b5
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-07-11T19:53:54Z

    test(jqLite): make iframe contents() test less flaky
    
    Closes #8157

commit 3c7f0f7a367eb5e333843a120f29fbf44f017687
Author: Paul Harris <git@teamharris.info>
Date:   2014-06-27T09:37:03Z

    test(filter): fix typo in descriptions
    
    Two descriptions contain typo's to the word predicate.
    
    Closes #8004

commit d25975438ae085a526bde9ed2cecd52939f8a787
Author: Izhaki <roey@gefri.org>
Date:   2014-07-03T16:24:49Z

    docs($compile): fix template and replace properties' docs
    
    Closes #8062

commit 1c9ab40d286ffdb1b41d30ca8d861b53175bfc24
Author: Andrew Tarry <atarry@brighttalk.com>
Date:   2014-07-08T16:18:38Z

    fix($cookie): use decodeURIComponent instead of unescape for cookie reading
    
    the self.cookies method in $browser was using escape and unescape to handle the cookie name and value. These methods are deprecated and cause problems with some special characters (€). The method has been changed to use the replacement encodeURIComponent and decodeURIComponent.
    
    Closes #8125
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit d6876f2906a9a1870cb1754089e652b813952202
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-07-16T16:06:48Z

    test($http): ignore date-toJSON test if running in IE8
    
    IE8 does not implement Date.prototype.toISOString(), which is necessary for this feature. The
    feature still works if this method is polyfilled, but these tests are not run with polyfills.
    
    (Added to master branch to keep tree in sync)

commit 4adc44a3d17f4a06668eaba7f7cead7d799944e5
Author: Max <maxbruchmann@gmail.com>
Date:   2014-07-15T15:28:06Z

    docs(guide/forms): fix controller name in example
    
    The "Binding to form and control state" sample had the wrong controller name
    
    Closes #8206

commit e8066c4b4ce11496b0d8f39e41b4d753048bca2d
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2013-12-11T20:54:37Z

    feat($compile): explicitly request multi-element directive behaviour
    
    Directives which expect to make use of the multi-element grouping feature introduced in
    1.1.6 (https://github.com/angular/angular.js/commit/e46100f7) must now add the property multiElement
    to their definition object, with a truthy value.
    
    This enables the use of directive attributes ending with the words '-start' and '-end' for
    single-element directives.
    
    BREAKING CHANGE: Directives which previously depended on the implicit grouping between
    directive-start and directive-end attributes must be refactored in order to see this same behaviour.
    
    Before:
    
    ```
    <div data-fancy-directive-start>{{start}}</div>
      <p>Grouped content</p>
    <div data-fancy-directive-end>{{end}}</div>
    
    .directive('fancyDirective', function() {
      return {
        link: angular.noop
      };
    })
    ```
    
    After:
    
    ```
    <div data-fancy-directive-start>{{start}}</div>
      <p>Grouped content</p>
    <div data-fancy-directive-end>{{end}}</div>
    
    .directive('fancyDirective', function() {
      return {
        multiElement: true, // Explicitly mark as a multi-element directive.
        link: angular.noop
      };
    })
    ```
    
    Closes #5372
    Closes #6574
    Closes #5370
    Closes #8044
    Closes #7336

commit 9dce42b3c26eb02621723172a68725980369b849
Author: Dan Barua <danbarua@gmail.com>
Date:   2014-07-11T16:34:52Z

    fix($http): fix double-quoted date issue when encoding params
    
    This commit special cases date handling rather than calling toJSON as we always need
    a string representation of the object.
    
    $http was wrapping dates in double quotes leading to query strings like this:
      ?date=%222014-07-07T23:00:00.000Z%22
    
    Closes #8150
    Closes #6128
    Closes #8154

commit 8881606cd93cc42cb8295c0d63dac7b81e6cc8cc
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-07-15T18:53:27Z

    chore(travis): get npm dependencies from npm-bundle-deps

commit 7e6e0d6a39cbbb37d4961ba8df594c3062bbf70d
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-07-15T20:57:23Z

    test(ngOptions): ensure that one-time bindings works in ngOptions
    
    Related #7700
    
    Closes #8029

commit 86d55c1ded21a5be6091344493d70c6dc4194e43
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-06-04T20:49:23Z

    perf(*): more performant interpolation and lazy one-time binding
    
    BEAKING CHANGE:
    Lazy-binding now happens on the scope watcher level.
    
    What this means is that given `parseFn = $parse('::foo')`,
    bind-once will only kick in when `parseFn` is being watched by a scope
    (i.e. `scope.$watch(parseFn)`)
    
    Bind-once will have no effect when directily invoking `parseFn` (i.e. `parseFn()`)

commit 840e889e5353156e6187f808bcf92ffe876235a0
Author: Christian <christian.probst.dk@gmail.com>
Date:   2014-07-10T14:20:01Z

    docs(orderBy filter): fix controller name in example
    
    Closes #8133
    Closes #8206

commit d7f730228d58d3a409846e64ba5d0120356691cc
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-07-11T20:27:55Z

    fix(select): force visual update in IE
    
    IE9, IE10 and IE11 would always show the first <option> as
    selected when the user moves from a null <option>
    to a non-null one in a non-null <select>.
    Even though the model was being updated correctly,
    visually, the first <option> always appeared selected.
    
    Setting the `selected` property twice in a row
    seems to fix it in all the three versions mentioned above.
    
    Closes #7692
    Closes #8158

commit 4f45bf1a41cd69a01e76f81438877461a755872a
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-15T13:00:48Z

    style($route): convert tab indent to spaces

commit 92bceb5c5b6e4a5a8fee01e1e0dfcf4674858cf2
Author: Sekib Omazic <sekib.omazic@gmail.com>
Date:   2014-03-19T11:30:23Z

    fix(orderBy): correctly order by date values
    
    Closes #6675
    Closes #6746

commit 528f56a690295650f54eeb2238609446635c5db0
Author: Jason Miller <jbradfordmiller@gmail.com>
Date:   2014-02-18T23:26:00Z

    fix(ngRoute): remove unnecessary call to decodeURIComponent
    
    Since `$location.$$path` is already decoded, doing an extra `decodeURIComponent` is both unnecessary
    and can cause problems. Specifically, if the path originally includes an encoded `%` (aka `%25`),
    then ngRoute will throw "URIError: URI malformed".
    
    Closes #6326
    Closes #6327

commit 345ed5d1c73f38a6032c4c2b869742502da807ea
Author: Wladimir Coka <wlacoka@gmail.com>
Date:   2013-11-21T21:37:35Z

    refactor($parse): improve readability on conditional assignment
    
    Use logical OR operator instead of if statement
    
    Closes #5065

commit 64b177377c2aa8ae97c6f8752b69424d70a4fb4e
Author: Wladimir Coka <wlacoka@gmail.com>
Date:   2013-11-21T21:35:47Z

    refactor($http): improve readability on conditional assignment
    
    Use ternary operator instead of if statement
    
    Closes #5065

commit 8c5cbcba20dfccbd01c246984d985378dcc197b5
Author: Wladimir Coka <wlacoka@gmail.com>
Date:   2013-11-21T21:34:50Z

    refactor(dateFilter): improve readability on conditional assignment
    
    Use ternary operator instead of if statement
    
    Closes #5065

commit 78d2620576386df9f037e87ef4b09c60e8694a77
Author: Wladimir Coka <wlacoka@gmail.com>
Date:   2013-11-21T21:31:27Z

    refactor($compile): improve readability on conditional assignment
    
    Use ternary operator instead of if statement
    
    Closes #5065

commit 1453fb72ffc1c013a1483886fd4926c789ae42b0
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-14T21:40:47Z

    docs(guide/unit-testing): add info on testing element transclude directives
    
    Closes #4505
    Closes #8197

commit 6f776102b23f413f7f2443efe62beaac2be91add
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-07-15T00:34:53Z

    chore(travis): increase browserNoActivityTimeout
    
    We’ve seen many failures recently because of Karma killing a browser
    after browserNoActivityTimeout. It’s possible that this is not any issue
    other than super slow network / proxy.
    
    Will try higher timeout and observe for a while.

commit 42d497d1da807895f61f935c88dbc5b5539fdcd9
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-07-15T00:31:00Z

    chore(travis): enable SL video recording

commit db464d3bccbae21a594fe3c9b378bd90cf50bfc7
Author: Vojta Jina <vojta.jina@gmail.com>
Date:   2014-07-10T17:44:55Z

    test(jqLite): increase timeout and add a label
    
    This test has been flaky on Sauce+IE.
    I think 2secs might be not enough for IE sometimes.

commit 0113f2257415422729d5c2a9bdba76c1d0a17a13
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-14T17:30:32Z

    fix(csp): fix autodetection of CSP + better docs
    
    CSP spec got changed and it is no longer possible to autodetect if a policy is
    active without triggering a CSP error:
    
    https://github.com/w3c/webappsec/commit/18882953ce2d8afca25f685557fef0e0471b2c9a
    
    Now we use `new Function('')` to detect if CSP is on. To prevent error from this
    detection to show up in console developers have to use the ngCsp directive.
    
    (This problem became more severe after our recent removal of `simpleGetterFn`
     which made us depend on function constructor for all expressions.)
    
    Closes #8162
    Closes #8191

commit 02c0ed27bc375d5352fefdd7e34aad9758621283
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-07-14T16:46:56Z

    fix($rootScope): remove support for a watch action to be a string
    
    BREAKING CHANGE:
    
    Previously, it was possible for an action passed to $watch
    to be a string, interpreted as an angular expresison. This is no longer supported.
    The action now has to be a function.
    Passing an action to $watch is still optional.
    
    Before:
    
    ```js
    $scope.$watch('state', ' name="" ');
    ```
    
    After:
    
    ```js
    $scope.$watch('state', function () {
      $scope.name = "";
    });
    ```
    
    Closes #8190

commit 3dafcba9c1738b85f3adceaac90b747a1b595ea8
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-11T00:10:49Z

    feat(ngTransclude): allow ngTransclude to be used as an element
    
    Closes #8141

commit 071cbdb2727005e6d39918ad5c661f230b18c2e9
Author: standup75 <me@standupweb.net>
Date:   2014-07-11T17:05:45Z

    docs(ngAnimate): ensure the CSS breakdown example uses a compound selector

commit a2c7cf9fb26637b89633cb7f33f97a9da76cfdb9
Author: Jesse Palmer <jesselpalmer@gmail.com>
Date:   2014-07-13T03:53:05Z

    docs($http): remove invalid JSDOC tags for patch() method
    
    The @methodOf tag was causing a warning on build. I removed the tag and changed the @name to match
    the previous comment blocks.
    
    Closes #8170

commit af20a8aac62867b241f98389f03e3c38323b6c85
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-13T03:23:32Z

    docs($parse:isecdom): add a section about return values and CoffeeScript
    
    Closes #7973

commit d15cea48c3b795d7eb65bc5b4f9689effaab5737
Author: Erin Altenhof-Long <ealtenhof@google.com>
Date:   2014-07-11T18:10:20Z

    docs(CHANGELOG): add v1.3.0-beta.15 and v1.2.20 changes

commit 5f6b378e39a5f05ecf4a093ea31e437ac5efb01f
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-07-07T19:00:01Z

    chore($parse): remove simpleGetter optimizations as they're no longer valid
    
    Closes #8101

commit 20b0c2420bc80fbe4f11a8b27a9ee4a4ad154d9d
Author: Pete Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-10T21:44:34Z

    docs(guide/migrate): add breaking changes for 1.3
    
    See #8072

commit 81cd83613701244e8f92c012677c70bfc3eb81b9
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-07-09T09:12:56Z

    docs(guide): switch from ngmin to ng-annotate
    
    ng-annotate is an independent alternative to ngmin that is non-invasive
    and more performant. For the background around the switch, see the discussion
    at:
    https://github.com/btford/ngmin/issues/93
    
    Closes #8117

commit 012ab1f8745c8985d3f132c2dfa8fd84e7dc7041
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-07-10T18:19:18Z

    fix(jqLite): correctly dealoc svg elements in IE
    
    SVG elements in IE don't have a `.children` but only `.childNodes` so it broke.
    We started using `.children` for perf in e35abc9d2fac0471cbe8089dc0e33a72b8029ada.
    
    This also acts as a perf improvements, since
    `getElementsByTagName` is faster than traversing the tree.
    
    Related #8075

commit 9c5b407fd1e296dd525c129743f2b2b47da4dc0d
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-07-10T17:38:24Z

    fix(jqLite): remove exposed dealoc method
    
    The method doesn't exist in jQuery,
    and there's shouldn't be any need for it

commit 38bdb4067512373f6f46199c353bf91db73ee087
Author: Erin Altenhof-Long <ealtenhof@google.com>
Date:   2014-07-10T16:51:11Z

    docs(e2e-testing): fix broken protractor docs link

commit 2e84cf92745d006c54bb22042bed1845dbc78710
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-09T13:54:09Z

    docs(ngModel): further mods to $viewValue semantics
    
    Closes #8110

commit c4c8fbddd07be9c1f927bc165228532198897fda
Author: Igor Minar <igor@angularjs.org>
Date:   2014-07-09T13:37:10Z

    chore(travis): disable our npm registry cache

commit 9630d716e18442698fb3c0e49213bb21013f96e7
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-07-09T10:41:46Z

    chore(travis): disable npm spinner & enable HTTP logs
    
    It's good to have HTTP logs on Travis for debugging purposes and the spinner
    doesn't integrate with Travis very well & messes the output.

commit cf4f85f62b28fa18db32deef66814e88d86eda5f
Author: fuqcool <fuqcool@gmail.com>
Date:   2014-07-07T20:58:02Z

    docs(error/$sce/insecurl): fix links to $sce and $sceDelegateProvider

commit 93510eb51bccb51b75b0edcd74f9b4190a8638c8
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-07-02T23:09:52Z

    chore(tests): fix warning about a non-unique element locator in e2e tests

commit 88a325771b80ba3ab9616a53958c89595687b314
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-07-08T20:17:20Z

    chore(e2e): update protractor to 1.0.0-rc4
    
    This change contains a stability improvement to use data URLs instead of
    about:blank for resetting the URL.

commit 36831eccd1da37c089f2141a2c073a6db69f3e1d
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-06-23T21:17:31Z

    refactor(jshint): reduce duplication & test all JS files

commit 7d4f0d79bd2dba8450edf01b63e58317a84dd116
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-07-08T13:49:18Z

    chore(jshint): update grunt-contrib-jshint

commit 5963b5c69f5dc145c9535f734c43ee6027ae24bd
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T11:36:26Z

    docs(guide/$location): update note about getter/setters

commit 621f678b2d468555a858bc6fd8c9d2939ce397a2
Author: Domenico Matteo <matteo.domenico@gmail.com>
Date:   2014-07-03T13:46:23Z

    docs(guide/i18n): fix typo

commit b9fcf017316d37e91959949f56692644ce09d54a
Author: Brian Ford <btford@umich.edu>
Date:   2014-06-25T23:50:00Z

    feat(ngModel): bind to getters/setters
    
    Closes #768

commit 3f2232b5a181512fac23775b1df4a6ebda67d018
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-01T17:56:55Z

    feat($controller): disable using global controller constructors
    
    With the exception of simple demos, it is not helpful to use globals
    for controller constructors. This adds a new method to `$controllerProvider`
    to re-enable the old behavior, but disables this feature by default.
    
    BREAKING CHANGE:
    `$controller` will no longer look for controllers on `window`.
    The old behavior of looking on `window` for controllers was originally intended
    for use in examples, demos, and toy apps. We found that allowing global controller
    functions encouraged poor practices, so we resolved to disable this behavior by
    default.
    
    To migrate, register your controllers with modules rather than exposing them
    as globals:
    
    Before:
    
    ```javascript
    function MyController() {
      // ...
    }
    ```
    
    After:
    
    ```javascript
    angular.module('myApp', []).controller('MyController', [function() {
      // ...
    }]);
    ```
    
    Although it's not recommended, you can re-enable the old behavior like this:
    
    ```javascript
    angular.module('myModule').config(['$controllerProvider', function($controllerProvider) {
      // this option might be handy for migrating old apps, but please don't use it
      // in new ones!
      $controllerProvider.allowGlobals();
    }]);
    ```

commit d5305d565285ed805278ad7ad71b3b34b3e761c6
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T08:21:24Z

    docs(select): update example to use a module

commit f9d88198615ead0f0fcbc70018f8cba3305bec4c
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T08:12:10Z

    docs(guide/expression): update examples to use modules

commit a5f6a92c8c29115eb85b6987e64fe5987fe2694a
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:58:23Z

    docs(linky): update example to use a module

commit 282ed94cf99ebf12af19ac63004ffeceabcbfe4d
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:56:26Z

    docs(angular.copy): update example to use a module

commit 72794528981396670735b9dca513aab96c8d53ae
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:55:38Z

    docs($sanitize): update example to use a module

commit 7adcbb06c2e834375fb0394b3c0a123ef5466e81
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:53:58Z

    docs(guide/scope): update examples to use modules

commit 470ad11b2aa08067bca5d220a46d9436818fb970
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:51:38Z

    docs(guide/forms): update examples to use modules

commit 9caff0df97c931d172a0828b4158accfe438093f
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:50:12Z

    docs($location): update example to use a module

commit c0360890c58858e2d3a7ee25e0eeae3c5d32e96c
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:49:10Z

    docs($cookies): update examples to use modules

commit dba8b7e95895cd1991fa057b8c85e8d4012b7beb
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:48:11Z

    docs($sce): update example to use array annotations

commit b3da9467af82afd9519dfb251561205a5bfb25ea
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:40:47Z

    docs(orderBy): update examples to use modules

commit e89916cf0ade8c999d73990f076c0a5ece8eba2a
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:39:52Z

    docs(limitTo): update example to use a module

commit ba2f606143d2041d0cbbc9b641b95719319c4b0d
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:38:49Z

    docs(ngTransclude): update example to use a module

commit 95c2738244172ab3aff215e622a610dbb30631d6
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:38:21Z

    docs($log): update example to use a module

commit e83c5ba68e9a154a28c7045042502af180623a00
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:38:00Z

    docs(ngPluralize): update example to use a module

commit 474251928ecba842610ea0aee3b0f51f317e0dc9
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:33:23Z

    docs(ngSwitch): update example to use a module

commit aecdd9d630aad424d487c91ff90463bd8e026660
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:32:54Z

    docs(ngInit): update example to use a module

commit 1534529f8ce746140bcd66725c748ae70bfb4fdb
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:31:00Z

    docs(ngModelOptions): update examples to use modules

commit 0a1042535e4085f074854aa32501703d24953a87
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:30:02Z

    docs(ngValue): update example to use a module

commit 39c7c909fb3a6ec5f79d66227ea84b075159b888
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:28:44Z

    docs(ngList): update example to use a module

commit d28a0bf49e81037fd73d52449c04d571218fc787
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:19:52Z

    docs(ngInclude): update example to use a module

commit d35f50ee11af5d20518a62c750753da9c7c7a8dc
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:18:52Z

    docs($interval): update example to use a module

commit 74014f57edd45e1628db501ab7a44b8dcb741b1b
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:15:17Z

    docs(filters): update examples to use modules

commit 0cddc5c7b4f726448a660d8fa63b2502d6c28484
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:12:39Z

    docs(ngController): update examples to use modules

commit f3567b257cb8709ee08250d28981e257bb6672bf
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:10:03Z

    docs($window): update example to use a module

commit 84dc989cf029b2a5940a04fb99ad3ff9e0728e19
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:07:04Z

    docs(ngSubmit): update example to use a module

commit 1bce5bb3bb119447b4d4882c4b59613eb8e13886
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:06:11Z

    docs(ngBind): update examples to use modules

commit 28310583a9f746f920f47d04e289d1819edf12d0
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:05:28Z

    docs($http): update example to use a module

commit 7ccab812fde33f40f7fa30a48d4d6082257fd1d4
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-08T06:03:59Z

    docs($document): update example to use a module

commit e293975b1aac9ea08d4c811d92fae43700dd20ff
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-07T21:23:02Z

    docs(ngChange): update example to use a module

commit 86889b3b3cd850ef983a75acdfb9cabea4af8c4b
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-07T21:22:46Z

    docs(ngModel): update examples to use modules

commit b9faec0673ce8b26bfb1ba6073a7d8379b57a9eb
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-07T21:16:47Z

    docs(formDirective): update example to use a module

commit e1f3c0cce84f597af6920a5e32be4a1673c91fab
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-07T20:53:14Z

    docs($compile): update example to use a module

commit 59c090127f3f41ccf4ad902abcc543f0dcef0a18
Author: Brian Ford <btford@umich.edu>
Date:   2014-07-07T20:47:37Z

    docs($anchorScroll): update example to use a module

commit a88c215f17829c1cfdec36bc1ef40bae10c41dff
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-07-07T20:21:23Z

    fix(input): escape forward slash in email regexp
    
    This messed up with syntax coloring and variable hovering in chrome developer tools and made debugging really difficult.
    
    Closes #8096
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 9b3961ce09dc15ccdd57b94732092cb3da69501e
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-07-07T17:28:12Z

    chore(tests): increase timeout for navigation in ng-href tests to avoid timeouts
    
    Previously, the timeout for ng-href tests waiting for the url change after a link
    was clicked was only 1000 ms. This was causing some flaky timeouts, so increasing
    the wait to 5000 ms.

commit af6f943a22f26cf2968f0ae3a1fab2fd09b52a2b
Author: Kevin Brogan <kevin@brogan.ca>
Date:   2014-01-28T21:16:59Z

    fix(input): modify email validation regexp to match rfc1035
    
    Previously, domain parts which began with or ended with a dash, would be accepted as valid. This CL matches Angular's email validation with that of Chromium and Firefox.
    
    Closes #6026
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 0a51a05d4eaa398c8341f241a3d2f36eaac4a939
Author: Bill Neubauer <wcn@google.com>
Date:   2014-07-06T03:46:14Z

    docs(tutorial/step-9): link to list of filters rather than filterProvider
    
    Closes #8082

commit 095848915ba83cef5e6047af7f43089f9765fb03
Author: Chris Kuehl <chris.kuehl2@rackspace.com>
Date:   2014-07-03T21:24:15Z

    docs(error/$rootScope/inprog): fix $timeout typo
    
    Closes #8071

commit 920c369f3d7ca906ce69f43371e65c5bd5732c43
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-03T21:04:18Z

    test(input): simplified $apply syntax

commit f3cb2741161353f387d02725637ce4ba062a9bc0
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-06-14T13:04:37Z

    fix(ngModel): test & update correct model when running $validate
    
    If `$validate` is invoked when the model is already invalid, `$validate`
    should pass `$$invalidModelValue` to the validators, not `$modelValue`.
    
    Moreover, if `$validate` is invoked and it is found that the invalid model
    has become valid, this previously invalid model should be assigned to
    `$modelValue`.
    
    Lastly, if `$validate` is invoked and it is found that the model has
    become invalid, the previously valid model should be assigned to
    `$$invalidModelValue`.
    
    Closes #7836
    Closes #7837

commit 1a9cb0a258de2b5ce58aa12d958b68adeff3a5e0
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-03T12:29:03Z

    docs($httpProvider): revert removal of comments
    
    Related to #7782

commit 6775972461ad157a787aeab2c18a6670af6e7603
Author: Cory Boyd <corytheboyd@gmail.com>
Date:   2014-06-11T06:44:14Z

    docs($httpProvider): add missing documentation
    
    Add documentation for $httpProvider default values
    
    Closes #7782

commit 1fcbb69f505fd856f5f2233afa32abe3929e7227
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-03T11:50:57Z

    chore(docs/css): add margin between ul and p elements
    
    Bootstrap CSS was removing the margin after ul elements if they were
    descendents of other ul elements. But if the ul was followed by a p
    then this looked terrible.
    
    Related to #5953

commit ae0de07a1b5b0a86f1516c09b923ae48a279a1e8
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-03T11:49:22Z

    docs(tutorial/step-0): remove hyphen and clarify items
    
    Closes #5953

commit b7c315558d0e988d674e675cb8a15bd87fe1b577
Author: Robert Kielty <rob.kielty@gmail.com>
Date:   2014-04-12T13:34:22Z

    docs(tutorial/step-7): improve injector information
    
    I attempted to tighten up the language around the DI overview so that it was clearer
    and more explicit. The sole responsibilities sentence was semantically jarring and
    I think looks better as a list.  Some minor grammar improvements.
    
    Closes #7099

commit c0e652722680d188252619e95c439a8fb71c8b4d
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-03T11:13:12Z

    docs(guide/controller): tweak initial example

commit be41adc99fd2d4a889a8055f568d09ae59bd440f
Author: cranesandcaff <patrick@cranesandcaffeine.com>
Date:   2014-06-28T01:18:07Z

    docs(guide/controller): only show best practice controller creation
    
    If it is not recommended to use a global function to create controllers,
    why should it be shown as possible in the documentation?
    
    One of the most common complaints about AngularJS is that it doesn't enforce
    any convention. This is intentional and I generally like this.
    However if we can avoid outright bad implementations in examples I believe
    we should.
    
    Closes #8011

commit 7e77521a7802176f5564be86ad5bab7bd1be26d8
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-03T09:13:21Z

    docs(guide/di): further clarification of what can be injected

commit f66d6541b71740980867342cea1d95cacb8a94cd
Author: Artiom Neganov <aneganov@gmail.com>
Date:   2014-06-28T15:05:06Z

    docs(guide/di): clarify what "services" can be injected into .config() and .run()
    
    Closes #8106

commit 543cf1803b2a9a89b55115ad1b665bbc38feb1db
Author: Mike Haas <mike@emken.co>
Date:   2014-07-02T14:49:36Z

    docs($compile): fix minor typo
    
    Closes #8048

commit 39915836e0604723c5edb7d915d3f41c0abda65e
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-07-03T06:01:53Z

    docs($sce): fix code samples and example
    
    The code samples were using `<pre>` tags rather than code fences (```) so they were
    not being displayed correctly.
    
    The inline code example (defined by a `<example>` element) had been placed in an
    `@example` jsdoc tag, so rather than appearing inline at the declaration point in
    the text, they were being appended to the end of the document in the `Example` section.
    
    Closes #8053

commit 63e89524f06c6fa90af8d3fa9c84f87efbfe32e0
Author: Julie Ralph <ju.ralph@gmail.com>
Date:   2014-07-02T21:09:10Z

    chore(e2e): update protractor to 1.0.0-rc2 and add more logging
    
    Use the new options from the reporter to add more logging to end to end tests,
    and increase the Jasmine test timeout from 30 seconds to 60 seconds to allow for
    legitimately long-lasting tests.

commit c90cefe16142d973a123e945fc9058e8a874c357
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-07-02T00:24:58Z

    feat(input): support constant expressions for ngTrueValue/ngFalseValue
    
    ngTrueValue and ngFalseValue now support parsed expressions which the parser determines to be constant values.
    
    BREAKING CHANGE:
    
    Previously, these attributes would always be treated as strings. However, they are now parsed as
    expressions, and will throw if an expression is non-constant.
    
    To convert non-constant strings into constant expressions, simply wrap them in an extra pair of quotes, like so:
    
        <input type="checkbox" ng-model="..." ng-true-value="'truthyValue'">
    
    Closes #8041
    Closes #5346
    Closes #1199
warning (3,100): Lines 1, 8 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 81214498ab061c3909fd3204e100f28f4ef82baf
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-06-25T01:57:06Z

    chore(watchr-docs): remove watchr-docs.rb
    
    This file hasn't changed in forever, and doesn't seem to be in use any longer.
    
    Closes #7978

commit 894c7da2f3c88969404bd7178daec827093e2f90
Author: jpsimons <portersi@portersi-macbookpro2.roam.corp.google.com>
Date:   2014-07-02T17:31:01Z

    docs($location): update $location.search() jsdoc signature
    
    Closes #8050

commit f07af61f050fcdcece15c13ee8c6a6d32f86d3a1
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-06-10T05:00:34Z

    fix($animate): ensure that parallel class-based animations are all eventually closed
    
    When multiple classes are added/removed in parallel then $animate only closes off the
    last animation when the fallback timer has expired. Now all animations are closed off.
    
    Fixes #7766

commit b0ca5195e88a42611e933c49d7d2768b181b2d1b
Author: Jason Bedard <jason+github@jbedard.ca>
Date:   2014-06-15T06:46:31Z

    perf($compile): no longer need nodeType filter when setting $scope data
    
    Closes #7887

commit 85b77314ed8e4b45d7365a24a47349ed94672aeb
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-05-26T08:09:46Z

    feat(FormController): add `$rollbackViewValue` to rollback all controls
    
    Currently it is possible to use `ngModelOptions` to pend model updates until form is submitted, but in case the user wants to reset the form back to its original values he must call `$rollbackViewValue` on each input control in the form. This commit adds a `$rollbackViewValue` on the form controller in order to make this operation easier, similarly to `$commitViewValue`.
    
    Closes #7595
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit e18db78d7793b1e94d9b19ac15b89d39f21a5729
Author: Ayrat Aminev <airato.a@gmail.com>
Date:   2014-06-11T07:11:26Z

    fix($animate): remove the ng-animate className after canceling animation
    
    Closes #7784
    Closes #7801
    Closes #7894

commit ca752790d95480b7ad1125a7ddb52b726b987a24
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-06-05T22:56:24Z

    feat($animate): allow directives to cancel animation events
    
    Closes #7722

commit 8252b8be946367f1759065adf528adc908da00a2
Author: Matias Niemelä <matias@yearofmoo.com>
Date:   2014-06-19T02:25:20Z

    feat(ngAnimate): conditionally allow child animations to run in parallel with parent animations
    
    By default ngAnimate prevents child animations from running when a parent is performing an animation.
    However there are a cases when an application should allow all child animations to run without blocking
    each other. By placing the `ng-animate-children` flag in the template, this effect can now be put to
    use within the template.
    
    Closes #7946
warning (3,100): Lines 1, 2 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit 2c7d0857ccbdb3a0967acc20e4346a7e1a6be792
Author: Sekib Omazic <sekib.omazic@gmail.com>
Date:   2014-03-06T11:33:07Z

    fix($location): remove query args when passed in object
    
    Query args will be removed from $location search object if they are passed in as null or undefined object properties
    
    Closes #6565
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit b3b5015cb7919708ce179dc3d6f0d7d7f43ef621
Author: Carlo s A. Guillen <caguillen@google.com>
Date:   2014-06-30T23:32:36Z

    docs(CHANGELOG.md): add changes for 1.3.0-beta.14 and 1.2.19

commit c7c363cf8d4533f94c5534c83dd1c7135633ddd8
Author: Martin Staffa <mjstaffa@googlemail.com>
Date:   2014-06-25T18:34:55Z

    fix($http): don't remove content-type header if data is set by request transform
    
    Fixes #7910

commit 2e6144670d5bba6ac8ad000056c6c4cf349ec151
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-06-30T16:52:32Z

    style(parseSpec): make jshint happy

commit 77ada4c82d6b8fc6d977c26f3cdb48c2f5fbe5a5
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-06-26T22:25:11Z

    fix($parse): prevent invocation of Function's bind, call and apply
    
    BREAKING CHANGE:
    You can no longer invoke .bind, .call or .apply on a function in angular expressions.
    This is to disallow changing the behaviour of existing functions
    in an unforseen fashion.

commit db713a1c1b2cf1a9f5f9b52a0e2481be3b0cf1be
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-06-26T22:24:10Z

    refactor($parse): move around previous security changes made to $parse

commit 6081f20769e64a800ee8075c168412b21f026d99
Author: Jann Horn <jann@thejh.net>
Date:   2014-06-08T22:03:50Z

    fix($parse): forbid __proto__ properties in angular expressions
    
    __proto__ can be used to mess with global prototypes and it's
    deprecated. Therefore, blacklisting it seems like a good idea.
    
    BREAKING CHANGE:
    The (deprecated) __proto__ propery does not work inside angular expressions
    anymore.

commit 528be29d1662122a34e204dd607e1c0bd9c16bbc
Author: Jann Horn <jann@thejh.net>
Date:   2014-06-08T17:15:25Z

    fix($parse): forbid referencing Object in angular expressions
    
    It was possible to run arbitrary JS from inside angular expressions using the
    `Object.getOwnPropertyDescriptor` method like this since commit 4ab16aaa:
        ''.sub.call.call(
          ({})["constructor"].getOwnPropertyDescriptor(''.sub.__proto__, "constructor").value,
          null,
          "alert(1)"
        )()
    Fix that by blocking access to `Object` because `Object` isn't accessible
    without tricks anyway and it provides some other nasty functions.
    
    BREAKING CHANGE:
    This prevents the use of `Object` inside angular expressions.
    If you need Object.keys, make it accessible in the scope.

commit 2df721965bccdfbbaeed5d5624892accf698e768
Author: Igor Minar <igor@angularjs.org>
Date:   2014-06-30T15:57:08Z

    chore(saucelabs): add verbose tunnel logging flag
    
    This will log all requests going through the tunnel which is helpful when debugging flakes

commit 36625de0d3ebc1fc091af474d942c6ce16b0a1c0
Author: Igor Minar <igor@angularjs.org>
Date:   2014-06-30T15:48:25Z

    perf(forEach): use native for loop instead of forEach for Arrays

commit b59b04f98a0b59eead53f6a53391ce1bbcbe9b57
Author: Julien Sanchez <julien.sanchez@gmail.com>
Date:   2013-11-21T08:20:54Z

    fix(Angular.copy): preserve prototype chain when copying objects
    
    So far, angular.copy was copying all properties including those from
    prototype chain and was losing the whole prototype chain (except for Date,
    Regexp, and Array).
    
    Deep copy should exclude properties from the prototype chain because it
    is useless to do so. When modified, properties from prototype chain are
    overwritten on the object itself and will be deeply copied then.
    
    Moreover, preserving prototype chain allows instanceof operator to be
    consistent between the source object and the copy.
    Before this change,
    
        var Foo = function() {};
        var foo = new Foo();
        var fooCopy = angular.copy(foo);
        foo instanceof Foo; // => true
        fooCopy instanceof Foo; // => false
    
    Now,
    
        foo instanceof Foo; // => true
        fooCopy instanceof Foo; // => true
    
    The new behaviour is useful when using $http transformResponse. When
    receiving JSON data, we could transform it and instantiate real object
    "types" from it. The transformed response is always copied by Angular.
    The old behaviour was losing the whole prototype chain and broke all
    "types" from third-party libraries depending on instanceof.
    
    Closes #5063
    Closes #3767
    Closes #4996
    
    BREAKING CHANGE:
    
    This changes `angular.copy` so that it applies the prototype of the original
    object to the copied object.  Previously, `angular.copy` would copy properties
    of the original object's prototype chain directly onto the copied object.
    
    This means that if you iterate over only the copied object's `hasOwnProperty`
    properties, it will no longer contain the properties from the prototype.
    This is actually much more reasonable behaviour and it is unlikely that
    applications are actually relying on this.
    
    If this behaviour is relied upon, in an app, then one should simply iterate
    over all the properties on the object (and its inherited properties) and
    not filter them with `hasOwnProperty`.
    
    **Be aware that this change also uses a feature that is not compatible with
    IE8.**  If you need this to work on IE8 then you would need to provide a polyfill
    for `Object.create` and `Object.getPrototypeOf`.

commit ffdde26981739f28eb50f55bce4c85d71f72956c
Author: vaibhav kohli <vaibhav.khl@gmail.com>
Date:   2014-06-29T10:31:29Z

    style(Angular.js): remove extra whitespace

commit 075ba901f62da43a0e87a95945e4e91e9f721e81
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-06-29T04:59:16Z

    docs($rootScope): fix incorrect param name in $watchGroup description
    
    Closes #7834

commit 384c24808fe465fd5867ee89a91bab2dbbd05ba7
Author: Archer <jkmail308@gmail.com>
Date:   2014-06-28T09:51:53Z

    docs(guide/$location): fix a typo
    
    Change "window.location.path" to "window.location.pathname".
    
    Closes #8012

commit a87ffe37bfbbe22b67a6f8a4dfaa3211b9340d51
Author: Elnur Abdurrakhimov <elnur@elnur.pro>
Date:   2014-06-28T12:47:48Z

    docs(Getting Started): fix typo
    
    Closes #8015

commit bc595509ddfc6ab20165456bca24a9d8f006a25a
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-06-28T20:52:21Z

    test($interval): add tests making sure $interval uses the methods from $window

commit d3c191ea637cc3ad56cd393ba1897f9d260709e9
Author: ncuillery <nicolas.cuillery@gmail.com>
Date:   2014-06-28T16:52:31Z

    docs(input): fix a typo

commit 7e71acd1781ed44a7306d94338388c90f4420a24
Author: Shahar Talmi <shahar.talmi@gmail.com>
Date:   2014-06-27T20:43:53Z

    feat(jqLite): support isDefaultPrevented for triggerHandler dummies
    
    triggerHandler sends dummy events to an element, but although the event includes the preventDefault method, there is no way to see if it was called for the event. This is sometimes important when testing directives that use preventDefault
    
    Closes #8008
warning (3,100): Lines 1 in the commit body are longer than 100 characters. Body lines should not exceed 100 characters, except for compiler error messages or other "non-prose" explanation

commit b28b5caab1529b3970f10f0a4de43c0c975e3886
Author: Ciro Nunes <ciroanunes@gmail.com>
Date:   2014-01-20T13:21:31Z

    fix($http): add the PATCH shortcut back
    
    The shortcut was dropped because it had a lot of unkowns about PATCH.
    Since we already know that using PATCH is good
    (http://www.mnot.net/blog/2012/09/05/patch), and only IE8 has issues with that,
    let's add the shortcut back.
    
    Closes #5894

commit bdfc9c02d021e08babfbc966a007c71b4946d69d
Author: Michał Gołębiowski <m.goleb@gmail.com>
Date:   2014-06-23T22:07:30Z

    fix(core): drop the toBoolean function
    
    So far Angular have used the toBoolean function to decide if the parsed value
    is truthy. The function made more values falsy than regular JavaScript would,
    e.g. strings 'f' and 'no' were both treated as falsy. This creates suble bugs
    when backend sends a non-empty string with one of these values and something
    suddenly hides in the application
    
    Thanks to lgalfaso for test ideas.
    
    BREAKING CHANGE: values 'f', '0', 'false', 'no', 'n', '[]' are no longer
    treated as falsy. Only JavaScript falsy values are now treated as falsy by the
    expression parser; there are six of them: false, null, undefined, NaN, 0 and "".
    
    Closes #3969
    Closes #4277
    Closes #7960

commit e970df8554877f0d7aa87a8ee5cdd647f6f4b771
Author: Domenic Denicola <domenic@domenicdenicola.com>
Date:   2014-06-26T05:21:44Z

    docs($q): remove unnecessary $scope.apply wrapping
    
    As of Angular 1.2, this kind of thing is no longer necessary (thank goodness!)

commit a1c19c457b11cd1727ca5cd56d0c403d4246d444
Author: rodyhaddad <rody@rodyhaddad.com>
Date:   2014-06-26T19:31:02Z

    chore(ngMock): replace misplaced comma with semicolon

commit c4b654b03c9f3b0d2fb5625b96539145a6fd2cdd
Author: Laurent Curau <laurentcurau@gmail.com>
Date:   2014-06-24T10:06:22Z

    docs(guide/unit-testing): correct spelling

commit 1054dce4a9eaf4ad2ca3364179b75a465db3ec26
Author: Eddie Hedges <eddiehedges@gmail.com>
Date:   2014-06-26T15:11:52Z

    docs(guide/introduction): use durandal as an example of a framework
    
    To me knockout is a library that does data binding well.
    Durandal is a framework that uses knockout as it's data binding component.

commit 1296e7a72e3ff984dccf23e8de527daf7b3633f1
Author: m-tretyak <m.tretyak@gmail.com>
Date:   2014-06-26T17:20:19Z

    docs(srcset): fix mistake in example

commit 85f8b65442a51c24e8ccac54da37f3fc949f3737
Author: thorn0 <thorn.mailbox@gmail.com>
Date:   2014-06-20T09:15:14Z

    docs($location): hashPrefix, html5Mode are methods
    
    Closes #7915

commit d9763f1bd355190b9d4e5723e4632cbc232f0543
Author: Lucas Galfaso <lgalfaso@gmail.com>
Date:   2014-06-24T16:33:51Z

    fix($parse): handle constants as one-time binding expressions
    
    Handle constant expressions as one-time binding expressions.
    Avoids the infinite digest from
    https://github.com/angular/angular.js/pull/7960/files#r14136938
    
    Closes #7970

commit 91754a76e0ef9a7456a5b9819d1c5807c0a575bb
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-06-24T11:25:25Z

    fix(jqLite): never add to the cache for non-element/document nodes
    
    Calling `jqLite.data()` on a disallowed node type caused an empty object to be added to the
    cache. This could lead to memory leaks since we no longer clean up such node types when they are
    removed from the DOM.
    
    Closes #7966

commit 768a1912cf82990bef6b66770749d8be8789dbf5
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-06-24T12:58:49Z

    test(compile): check transclusion/scopes work with multi-element directives

commit 462dbb2016a218d84760b6da171f1b15c9e416c3
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-06-24T10:47:11Z

    fix(jqLite): don't attach event handlers to comments or text nodes
    
    We were attaching handlers to comment nodes when setting up bound transclusion
    functions. But we don't clean up comments and text nodes when deallocating so
    there was a memory leak.
    
    Closes #7913
    Closes #7942

commit 7f63e811ac66ea3e880a170c9b20db4b8c9f9291
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-06-24T11:08:45Z

    test($compile): check no memory leak with coexisting element transcludes
    
    If an element contains two "element" transcludes then the initial clone
    consists of only comment nodes.  The concern was that this meant that
    the transclude scopes would not be cleaned up.
    
    But it turns out that in the case that there are only comments then the
    scope is never attached to anything so we don't need to worry about cleaning
    it up.
    
    Later if a concrete element is created as part of the transclude then these
    elements will have destroy handlers.

commit cb43711f8fed04d011ac8c2fd2f86800e5930fda
Author: Peter Bacon Darwin <pete@bacondarwin.com>
Date:   2014-06-24T10:47:11Z

    test($compile): check for memory leaks in nested transclusion

commit 1f6a5a1a9255a2db19a1ea4c04cdbcdbb2850b6c
Author: Caitlin Potter <caitpotter88@gmail.com>
Date:   2014-06-22T19:37:41Z

    fix(input): improve html5 validation support
    
    This CL improves mocking support for HTML5 validation, and ensures that it works correctly along
    with debounced commission of view values.
    
    Closes #7936
    Closes #7937

commit deb008d638ae0bd5b79978c4988f36aec924b754
Author: Christophe Krebser <christophe.krebser@leshop.ch>
Date:   2014-06-17T12:49:53Z

    