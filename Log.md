1/27/15
* added registered/nonregistered users to stats page
* solved issue of job->recruiter being changed to user viewing - remember to use $MJob->save with false as second argument to avoid replacing the job->recruiter field

1/28/15
* fixed all the job listings that were affected by the previously-fixed issue