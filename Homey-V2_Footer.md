For Homey V2, Instead of
let allTokens = await Homey.flow.getTokens();
use
let allTokens = await Homey.flowToken.getFlowTokens()