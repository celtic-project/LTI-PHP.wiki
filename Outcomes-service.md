A grade book entry for a specific user is identified by their associated result sourcedid; this value is passed when the user launches the tool and is automatically retained by the library for future use.  The result sourcedid for the current user could be saved as a session variable as part of the `onLaunch` method, but the value may be obtained by loading the `UserResult` record from its user ID:

```
$user = LTI\UserResult::fromResourceLink($resourceLink, $ltiUserId);
```

The user's grade may be retrieved from the grade book in the platform using a read operation:

```
$outcome = new LTI\Outcome();
if ($resourceLink->doOutcomesService(LTI\ResourceLink::EXT_READ, $outcome, $user)) {
  $score = $outcome->getValue();
}
```

The user's grade may be saved to the grade book in the platform using a write operation:

```
$outcome = new LTI\Outcome($score);
$ok = $resourceLink->doOutcomesService(LTI\ResourceLink::EXT_WRITE, $outcome, $user);
```

The score should normally be a decimal value between 0 and 1, but the doOutcomesService method makes every effort to convert the value passed to a format which is accepted by the platform; for example, a percentage of 65% may be converted to a decimal 0.65.  If the value cannot be converted to a decimal and the platform supports the Outcomes extension service then an attempt will be made to use this service instead.  But the points possible for an *Outcome* object may also be specified; for example:

```
$outcome = new LTI\Outcome(65, 100);
```


The delete operation can be used to remove a grade from the grade book.

```
$outcome = new LTI\Outcome();
$resourceLink->doOutcomesService(LTI\ResourceLink::EXT_DELETE, $outcome, $user);
```

The additional properties of the `Outcome` object are only used by the *Scores* and *Results* services.  For example:

```
$score = 50;
$pointsPossible = 75;
$activityProgress = 'Submitted';
$gradingProgress = 'Pending';
$outcome = new LTI\Outcome($score, $pointsPossible, $activityProgress, $gradingProgress);
$ok = $resourceLink->doOutcomesService(LTI\ResourceLink::EXT_WRITE, $outcome, $user);
```

## Outcomes extension service

If the platform has not given access to the Outcomes service, then the `doOutcomesService` method will use the unofficial Outcomes extension service if available.  This has the same functionality but also supports value types other than decimal (set using the `type` property of the `Outcome` object).
