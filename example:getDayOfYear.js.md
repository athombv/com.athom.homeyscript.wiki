Calculate the # of days since the beginning of the year.
Return thenumber in a Better Logic numeric variabel DayOfYear
Running in Condition from the Flow Editor (always return True!) it is possible to use the Tag DayOfYear in the Action Column. 

```js
// getDayOfYear.js
// Get the Day of the Year and set it to a BetterLogic Var
// first create a numeric variable in BetterLogic with the name below: DayOfYear
// Relevant educational material: https://www.youtube.com/watch?v=-5wpm-gesOY 
let BLVarName="DayOfYear";
let testDay = new Date();

Date.prototype.getDayOfYear = function() {
  let thisYear = new Date(this.getFullYear(),0,1,0,0,0,0); //yyyy,jan=0, 1st day = 1, 0h,0min.,0 Sec.,0 mSec.
  let today = new Date(this.getFullYear(), this.getMonth(), this.getDate(),0,0,0,0); //today , 0h,0min.,0 Sec.,0 mSec.
  let aday = 24*60*60*1000; // 24h x Min x Sec x mSec.
  return  Math.round( 1+(today - thisYear)/aday) ; // Varies ~0.04 on non-DST vs DST days
};

let dayOfYear = testDay.getDayOfYear();
console.log(dayOfYear);
// for HomeyScript Tags/tokens
await setTagValue(BLVarName, {type: "number", title: BLVarName}, dayOfYear );

// or for for Better Logic, just use What you want! 
let BLApp = await Homey.apps.getApp({id:"net.i-dev.betterlogic" });
let result = await BLApp.apiPut("/" + BLVarName + "/" + dayOfYear );

return true;
```

This is a result from a Forum Request: https://forum.athom.com/discussion/4541/ok-homey-whats-the-current-day-number#p1
