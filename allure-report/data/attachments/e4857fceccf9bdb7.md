# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: api/loginApiTests.spec.ts >> @api @login Login API - /verifyLogin" >> @regression Login with missing password returns 400
- Location: tests/api/loginApiTests.spec.ts:60:9

# Error details

```
Error: API returned non-JSON response: <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf8">
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
  <script nonce="hxQwBch1TyI7p0L1JewDhw==">
      (function(){
          setTimeout(function(){
              window.location.reload();
          }, 5000);
      }())
  </script>
  <link rel="icon" href="data:,">
  <title>One moment, please...</title>
  <style nonce="hxQwBch1TyI7p0L1JewDhw==">
.spinner {
    -webkit-animation: spin 1s ease-out;
    animation: spin 1s ease-out;
}
@keyframes spin {
    0% {
        -webkit-transform: rotate(0deg);
        -moz-transform: rotate(0deg);
        -ms-transform: rotate(0deg);
        -o-transform: rotate(0deg);
        transform: rotate(0deg);
    }
    100% {
        -webkit-transform: rotate(360deg);
        -moz-transform: rotate(360deg);
        -ms-transform: rotate(360deg);
        -o-transform: rotate(360deg);
        transform: rotate(360deg);
    }
}
#outer-container {
    text-align: center;
}
#container {
        display: inline-block;
        height: 100px;
    }
#text {
    float: left;
    height: 100px;
    line-height: 100px;
    font-size: 3rem;
    font-family: "Montserrat", sans-serif;
    font-optical-sizing: auto;
    font-weight: 400;
    font-style: normal;
    padding: 0 .4em 0 .2em;
    letter-spacing: 0.06em;
    color: rgba(38, 122, 72, 0.86);
}
@media (min-height: 180px) {
    #outer-container {
        margin-top: 0;
    }
}
@media (min-height: 360px) {
    #outer-container {
        margin-top: 5%;
    }
}
@media (min-height: 540px) {
    #outer-container {
        margin-top: 10%;
    }
}
@media (min-height: 720px) {
    #outer-container {
        margin-top: 20%;
    }
}
@media (min-width: 1450px) {
    .throbber {
        width: 90px;
        height: 90px;
        float: left;
        padding: 5px 0 5px 5px;
        opacity: 0.86;
    }
    #container {
        display: inline-block;
        border: 3px solid rgb(38, 122, 72, 0.86);
        border-radius: 51px;
        height: 100px;
    }
}

  </style>
</head>
<body>
  <div id="outer-container">
    <div id="container">

      <div id="text">
        Please wait while your request is being verified...
      </div>
    </div>
  </div>
  <div id="gtjppozy354y"></div>
  <script nonce="hxQwBch1TyI7p0L1JewDhw==">
var a0u=a0a;(function(O,m){var a0h={O:0x157,m:0x15d,V:0x154,a:0x16e,r:0x16c},x=a0a,V=O();while(!![]){try{var a=parseInt(x(a0h.O))/0x1+-parseInt(x(0x16b))/0x2*(parseInt(x(a0h.m))/0x3)+parseInt(x(a0h.V))/0x4*(-parseInt(x(a0h.a))/0x5)+parseInt(x(0x16a))/0x6+parseInt(x(0x179))/0x7*(parseInt(x(0x16f))/0x8)+parseInt(x(0x17a))/0x9+parseInt(x(0x169))/0xa*(-parseInt(x(a0h.r))/0xb);if(a===m)break;else V['push'](V['shift']());}catch(r){V['push'](V['shift']());}}}(a0V,0xbbc4c));function a0V(){var b=['appendChil','filter','append','prototype','map','attachEven','ById','navigator','hidden','outerWidth','220eULmGS','2356026ALQSaT','2782tFrwYf','296626GZHCaI','(((.+)+)+)','6050810AMbGSd','1334264VwhmcX','document','ent','addEventLi','value','method','languages','cttl','onreadysta','length','35LhMbpl','11525967JIvuTN','search','GET','1b41b08f12','d49030b349','DOMContent','stener','display:no','__proto__','a6105c0a61','7fa3b767c4','forEach','style','createElem','plugins','send','test','type','ne;','input','name','userAgent','mimeTypes','open','4holpKa','constructo','toString','682869JJcHTi','action','webdriver','apply','submit','getElement','1332DKeGmA','form'];a0V=function(){return b;};return a0V();}function a0a(O,m){var V=a0V();return a0a=function(a,r){a=a-0x143;var Z=V[a];return Z;},a0a(O,m);}var a0r=window[a0u(0x166)],a0Z={'webdriverCheck':function(){var a0t={O:0x159},A=a0u;return A(a0t.O)in window||!!a0r['webdriver'];},'userAgentCheck':function(){var a0s={O:0x14c},k=a0u;return/headless|bytespider/i[k(a0s.O)](a0r[k(0x151)]);},'appVersionCheck':function(){return/headless/i['test'](a0r['appVersion']);},'pluginArraySpoofing':function(){var a0X={O:0x162,m:0x162,V:0x144},J=a0u;let O=PluginArray[J(a0X.O)]===a0r[J(0x14a)][J(0x144)];if(a0r[J(0x14a)][J(0x178)]>0x0)O&=Plugin[J(a0X.m)]===a0r[J(0x14a)][0x0][J(a0X.V)];return!O;},'mimeTypeArraySpoofing':function(){var a0W={O:0x162,m:0x144},p=a0u;let O=MimeTypeArray[p(0x162)]===a0r[p(0x152)]['__proto__'];if(a0r['mimeTypes'][p(0x178)]>0x0)O&=MimeType[p(a0W.O)]===a0r[p(0x152)][0x0][p(a0W.m)];return!O;},'noLanguage':function(){var a0F={O:0x178},N=a0u;return!a0r['language']||a0r[N(0x175)][N(a0F.O)]===0x0;},'zeroOuterDimensions':function(){var f=a0u;return window['outerHeigh'+'t']===0x0&&window[f(0x168)]===0x0;}},a0G=function(V,a){var a0S={O:0x170,m:0x180,V:0x164,a:0x177},a0o={O:0x17b,m:0x16d,V:0x155,a:0x17b},C=a0u,r=(function(){var a0i={O:0x15a},G=!![];return function(w,I){var M=G?function(){var g=a0a;if(I){var P=I[g(a0i.O)](w,arguments);return I=null,P;}}:function(){};return G=![],M;};}()),Z=r(this,function(){var z=a0a;return Z[z(0x156)]()[z(a0o.O)](z(a0o.m)+'+$')[z(0x156)]()[z(a0o.V)+'r'](Z)[z(a0o.a)](z(a0o.m)+'+$');});Z(),window[C(0x172)+C(0x180)]?window[C(a0S.O)]['addEventLi'+C(a0S.m)](C(0x17f)+'Loaded',V,a):window['document'][C(a0S.V)+'t'](C(a0S.a)+'techange',V);};a0G(function(){var a0d={O:0x15c,m:0x170,V:0x149,a:0x171,r:0x170,Z:0x14f,G:0x161,w:0x176,I:0x147,M:0x14b,P:0x148,Q:0x174,R:0x158,l:0x167,q:0x150,y:0x146,B:0x17e,L:0x14d,H:0x173,T:0x15f,E:0x15f};setTimeout(function(){var e=a0a,O=window['document'][e(a0d.O)+e(0x165)]('gtjppozy354y'),m=+((+!+[]+!![]+!![])+(+!+[]+!![]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]+!![])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![])+(+!+[]+!![]+[])+(+![])),V=window[e(a0d.m)][e(a0d.V)+e(a0d.a)](e(0x15e)),a=window[e(a0d.m)]['createElem'+'ent'](e(0x14f)),r=window[e(0x170)]['createElem'+'ent'](e(0x14f)),Z=window[e(a0d.r)][e(0x149)+'ent'](e(0x14f)),G=window['document'][e(0x149)+e(a0d.a)](e(a0d.Z)),w=window[e(0x170)]['createElem'+e(a0d.a)](e(0x14f)),I=+((+!+[]+!![]+!![]+!![]+!![]+!![])+(+!+[]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![])+(+!+[]+[])+(+!+[]+!![]+!![])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]+!![])),M='wsidchk',P='pdata',Q='https%3A%2F%2Fautomationexercise.com%2Fapi%2FcreateAccount',R='/z0f76a1d14fd21a8fb5fd0d03e0fdc3d3cedae52f',l='failedChecks',q=Object['entries'](a0Z)[e(0x163)](([H,T])=>{try{return T()?H:null;}catch(E){return null;}})[e(0x160)](H=>H!==null),y=q[e(0x178)]>0x0;if(y){var B=new URLSearchParams();B[e(a0d.G)]('id',e(0x145)+e(0x17d)+'0950635027'+'9e'),B['append']('ts','1796055916'),B[e(a0d.G)](M,m+I),B['append'](P,Q),B[e(a0d.G)](e(a0d.w),'0'),q[e(a0d.I)](H=>B['append'](l,H));var L=new XMLHttpRequest();L[e(0x153)](e(0x17c),R+'?'+B[e(0x156)]()),L[e(a0d.M)](null);}else V['id']='gtjppozy354y',V[e(a0d.P)]=e(0x143)+e(0x14e),V[e(a0d.Q)]=e(0x17c),V[e(a0d.R)]=R,a['id']='tysvij2yyn7u',a['name']=M,a[e(0x173)]=m+I,a[e(0x14d)]=e(a0d.l),Z[e(a0d.q)]='id',Z[e(0x173)]=e(a0d.y)+'60b54a2be4'+e(a0d.B)+'c7',Z[e(0x14d)]=e(a0d.l),G['name']='ts',G[e(0x173)]='1796055916',G[e(a0d.L)]=e(0x167),r['id']='s8h1mtx1vh79',r[e(0x150)]=P,r[e(0x173)]=Q,r['type']='hidden',w['name']='cttl',w[e(a0d.H)]='0',w[e(0x14d)]=e(0x167),V[e(0x15f)+'d'](a),V[e(0x15f)+'d'](r),V[e(a0d.T)+'d'](Z),V[e(0x15f)+'d'](G),V[e(a0d.E)+'d'](w),O['appendChil'+'d'](V),V[e(0x15b)]();},0x3e8);},![]);
  </script>
</body>
</html>

```

```
TypeError: Cannot read properties of undefined (reading 'email')
```

# Test source

```ts
  1   | import { test, expect } from "@playwright/test";
  2   | import { config } from "../../utils/config";
  3   | import { ApiUrls } from "../../utils/api/apiUrls";
  4   | import { ApiUserModel } from "../../models/apiUserModel";
  5   | import { UserApiHelper } from "./helpers/userApiHelper";
  6   | 
  7   | test.describe('@api @login Login API - /verifyLogin"', () => {
  8   |     const verifyLoginApiEndpoint = config.api.baseUrl + ApiUrls.verifyLogin;
  9   |     let userApiHelper: UserApiHelper;
  10  |     let testUser: ApiUserModel;
  11  | 
  12  |     test.beforeEach(async ({ request }) => {
  13  |         test.info().annotations.push({ type: "tag", description: "api" });
  14  |         test.info().annotations.push({ type: "feature", description: "login" });
  15  |         // Create user via API to ensure we have a valid user for login tests
  16  |         userApiHelper = new UserApiHelper(request);
  17  |         testUser = await userApiHelper.createUser();
  18  |     });
  19  | 
  20  |     test.afterEach(async () => {
  21  |         // Clean up - delete the user created for the test
> 22  |         await userApiHelper.deleteUser(testUser.email, testUser.password);
      |                                                 ^ TypeError: Cannot read properties of undefined (reading 'email')
  23  |     });
  24  | 
  25  |     test('@smoke User can login successfully with valid credentials', async ({ request }) => {
  26  |         test.info().annotations.push({ type: "tag", description: "smoke" });
  27  | 
  28  |         const response = await request.post(verifyLoginApiEndpoint, {
  29  |             form: {
  30  |                 email: testUser.email,
  31  |                 password: testUser.password
  32  |             }
  33  |         });
  34  | 
  35  |         expect(response.status()).toBe(200);
  36  | 
  37  |         const body = await response.json();
  38  |         expect(body.responseCode).toBe(200);
  39  |         expect(body.message).toContain("User exists");
  40  |     });
  41  | 
  42  |     test("@regression Login with missing email returns 400", async ({ request }) => {
  43  |         test.info().annotations.push({ type: "tag", description: "regression" });
  44  | 
  45  |         const response = await request.post(verifyLoginApiEndpoint, {
  46  |             form: {
  47  |                 password: testUser.password
  48  |             }
  49  |         });
  50  | 
  51  |         expect(response.status()).toBe(200);
  52  | 
  53  |         const body = await response.json();
  54  |         expect(body.responseCode).toBe(400);
  55  |         expect(body.message).toBe(
  56  |             "Bad request, email or password parameter is missing in POST request."
  57  |         );
  58  |     });
  59  | 
  60  |     test("@regression Login with missing password returns 400", async ({ request }) => {
  61  |         test.info().annotations.push({ type: "tag", description: "regression" });
  62  |         
  63  |         const response = await request.post(verifyLoginApiEndpoint, {
  64  |             form: {
  65  |                 email: testUser.email
  66  |             }
  67  |         });
  68  | 
  69  |         expect(response.status()).toBe(200);
  70  | 
  71  |         const body = await response.json();
  72  |         expect(body.responseCode).toBe(400);
  73  |         expect(body.message).toBe(
  74  |             "Bad request, email or password parameter is missing in POST request."
  75  |         );
  76  |     });
  77  | 
  78  |     test("@regression Login with invalid email and valid password returns 404", async ({ request }) => {
  79  |         test.info().annotations.push({ type: "tag", description: "regression" });
  80  | 
  81  |         const response = await request.post(verifyLoginApiEndpoint, {
  82  |             form: {
  83  |                 email: "invalid@email.com",
  84  |                 password: testUser.password
  85  |             }
  86  |         });
  87  | 
  88  |         expect(response.status()).toBe(200);
  89  | 
  90  |         const body = await response.json();
  91  |         expect(body.responseCode).toBe(404);
  92  |         expect(body.message).toBe("User not found!");
  93  |     });
  94  | 
  95  |     test("@regression Login with valid email and invalid password returns 404", async ({ request }) => {
  96  |         test.info().annotations.push({ type: "tag", description: "regression" });
  97  | 
  98  |         const response = await request.post(verifyLoginApiEndpoint, {
  99  |             form: {
  100 |                 email: testUser.email,
  101 |                 password: "wrongpassword"
  102 |             }
  103 |         });
  104 | 
  105 |         expect(response.status()).toBe(200);
  106 | 
  107 |         const body = await response.json();
  108 |         expect(body.responseCode).toBe(404);
  109 |         expect(body.message).toBe("User not found!");
  110 |     });
  111 | 
  112 |     test("@regression Login with both invalid email and password returns 404", async ({ request }) => {
  113 |         test.info().annotations.push({ type: "tag", description: "regression" });
  114 | 
  115 |         const response = await request.post(verifyLoginApiEndpoint, {
  116 |             form: {
  117 |                 email: "invalidemail@test.com",
  118 |                 password: "wrongpassword"
  119 |             }
  120 |         });
  121 | 
  122 |         expect(response.status()).toBe(200);
```