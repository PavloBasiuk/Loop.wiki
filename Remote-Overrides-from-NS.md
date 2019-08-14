About Remote Overrides from NS
Notes:

Any overrides set within the Loop app itself for Pre-meal or Override mode buttons will take precedence over the remote overrides coming from NS, in case both exist at the same time. In other words, your remote actions will not trump Loop-set overrides.

To use remote overrides in Loop/NS, you will need to add openaps to your ENABLE line in your heroku settings (you should also already have careportal on that same line if you are using Loop...both of those are needed for remote overrides to work). Then, to implement a remote override, you will go to your NS careportal (the plus sign up in the righthand corner) and select "temporary target" from the dropdown menu in the "Event Type".

When entering a remote override in careportal, make sure you note the high-low BG range's order is backwards from Loop's usual low-high BG range order. Also, if you want to add an overall insulin needs adjustment as part of the remote override, you can add that in the Notes field of the temporary target. Simply enter 120 for example if you want a 120% of your overall insulin needs. Keep the adjustments in 10% increments similar to how overrides are selected within the Loop app.

You will also need an override preset setup in Loop named NSRemote for this to work. Capitals and lowercase lettering is important, use exactly as I've written it NSRemote. You can put whatever you want on the other lines for the preset...just important that the name matches. The values (such as BG targets and overall insulin needs) in that override will be over-written by whatever the last remote override received was...so those values will be changing all the time when you use remote overrides from Nightscout. You will not be tapping that NSRemote locally anyways...that is only there as a placeholder for the remote overrides to write to for Loop to use.

The Loop iPhone must have internet access for the remote overrides to work. Loop will not be able to "see" remote overrides being enacted/canceled unless the iPhone has cell coverage or wifi access and the NS site is working.

The Looping iPhone will post a notification to the Looper that a remote override has been set, and the remote override will display on the BG chart in the main Loop display.

A remote override set in NS cannot be cancelled by simply ending it in the Loop app itself. You must use Nightscout careportal’s “Cancel Temp Target” command to end a remote override (exception being an override that has a limited duration and just runs its time out. Those will not need to be cancelled intentionally if they just run to their scheduled end.) If you try to cancel a remote override in the Loop app itself, the override will simply be turned back on with the next Loop cycle if the override is still active in Nightscout.