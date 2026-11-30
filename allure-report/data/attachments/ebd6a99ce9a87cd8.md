# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: api/userAccountTests.spec.ts >> @api Update Account API - /updateAccount >> @regression Updating non-existing user returns 404
- Location: tests/api/userAccountTests.spec.ts:147:9

# Error details

```
Error: API returned non-JSON response: <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf8">
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
  <script nonce="5V3yw81Qa+XwF6rHYNEUww==">
      (function(){
          setTimeout(function(){
              window.location.reload();
          }, 5000);
      }())
  </script>
  <link rel="icon" href="data:,">
  <title>One moment, please...</title>
  <style nonce="5V3yw81Qa+XwF6rHYNEUww==">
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
  <script nonce="5V3yw81Qa+XwF6rHYNEUww==">
var a0u=a0a;(function(O,m){var a0h={O:0x157,m:0x15d,V:0x154,a:0x16e,r:0x16c},x=a0a,V=O();while(!![]){try{var a=parseInt(x(a0h.O))/0x1+-parseInt(x(0x16b))/0x2*(parseInt(x(a0h.m))/0x3)+parseInt(x(a0h.V))/0x4*(-parseInt(x(a0h.a))/0x5)+parseInt(x(0x16a))/0x6+parseInt(x(0x179))/0x7*(parseInt(x(0x16f))/0x8)+parseInt(x(0x17a))/0x9+parseInt(x(0x169))/0xa*(-parseInt(x(a0h.r))/0xb);if(a===m)break;else V['push'](V['shift']());}catch(r){V['push'](V['shift']());}}}(a0V,0xbbc4c));function a0V(){var b=['appendChil','filter','append','prototype','map','attachEven','ById','navigator','hidden','outerWidth','220eULmGS','2356026ALQSaT','2782tFrwYf','296626GZHCaI','(((.+)+)+)','6050810AMbGSd','1334264VwhmcX','document','ent','addEventLi','value','method','languages','cttl','onreadysta','length','35LhMbpl','11525967JIvuTN','search','GET','1b41b08f12','d49030b349','DOMContent','stener','display:no','__proto__','a6105c0a61','7fa3b767c4','forEach','style','createElem','plugins','send','test','type','ne;','input','name','userAgent','mimeTypes','open','4holpKa','constructo','toString','682869JJcHTi','action','webdriver','apply','submit','getElement','1332DKeGmA','form'];a0V=function(){return b;};return a0V();}function a0a(O,m){var V=a0V();return a0a=function(a,r){a=a-0x143;var Z=V[a];return Z;},a0a(O,m);}var a0r=window[a0u(0x166)],a0Z={'webdriverCheck':function(){var a0t={O:0x159},A=a0u;return A(a0t.O)in window||!!a0r['webdriver'];},'userAgentCheck':function(){var a0s={O:0x14c},k=a0u;return/headless|bytespider/i[k(a0s.O)](a0r[k(0x151)]);},'appVersionCheck':function(){return/headless/i['test'](a0r['appVersion']);},'pluginArraySpoofing':function(){var a0X={O:0x162,m:0x162,V:0x144},J=a0u;let O=PluginArray[J(a0X.O)]===a0r[J(0x14a)][J(0x144)];if(a0r[J(0x14a)][J(0x178)]>0x0)O&=Plugin[J(a0X.m)]===a0r[J(0x14a)][0x0][J(a0X.V)];return!O;},'mimeTypeArraySpoofing':function(){var a0W={O:0x162,m:0x144},p=a0u;let O=MimeTypeArray[p(0x162)]===a0r[p(0x152)]['__proto__'];if(a0r['mimeTypes'][p(0x178)]>0x0)O&=MimeType[p(a0W.O)]===a0r[p(0x152)][0x0][p(a0W.m)];return!O;},'noLanguage':function(){var a0F={O:0x178},N=a0u;return!a0r['language']||a0r[N(0x175)][N(a0F.O)]===0x0;},'zeroOuterDimensions':function(){var f=a0u;return window['outerHeigh'+'t']===0x0&&window[f(0x168)]===0x0;}},a0G=function(V,a){var a0S={O:0x170,m:0x180,V:0x164,a:0x177},a0o={O:0x17b,m:0x16d,V:0x155,a:0x17b},C=a0u,r=(function(){var a0i={O:0x15a},G=!![];return function(w,I){var M=G?function(){var g=a0a;if(I){var P=I[g(a0i.O)](w,arguments);return I=null,P;}}:function(){};return G=![],M;};}()),Z=r(this,function(){var z=a0a;return Z[z(0x156)]()[z(a0o.O)](z(a0o.m)+'+$')[z(0x156)]()[z(a0o.V)+'r'](Z)[z(a0o.a)](z(a0o.m)+'+$');});Z(),window[C(0x172)+C(0x180)]?window[C(a0S.O)]['addEventLi'+C(a0S.m)](C(0x17f)+'Loaded',V,a):window['document'][C(a0S.V)+'t'](C(a0S.a)+'techange',V);};a0G(function(){var a0d={O:0x15c,m:0x170,V:0x149,a:0x171,r:0x170,Z:0x14f,G:0x161,w:0x176,I:0x147,M:0x14b,P:0x148,Q:0x174,R:0x158,l:0x167,q:0x150,y:0x146,B:0x17e,L:0x14d,H:0x173,T:0x15f,E:0x15f};setTimeout(function(){var e=a0a,O=window['document'][e(a0d.O)+e(0x165)]('gtjppozy354y'),m=+((+!+[]+!![]+!![])+(+!+[]+!![]+!![]+!![]+!![]+!![]+[])+(+!+[]+!![]+!![])+(+![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![])+(+!+[]+!![]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]+!![])),V=window[e(a0d.m)][e(a0d.V)+e(a0d.a)](e(0x15e)),a=window[e(a0d.m)]['createElem'+'ent'](e(0x14f)),r=window[e(0x170)]['createElem'+'ent'](e(0x14f)),Z=window[e(a0d.r)][e(0x149)+'ent'](e(0x14f)),G=window['document'][e(0x149)+e(a0d.a)](e(a0d.Z)),w=window[e(0x170)]['createElem'+e(a0d.a)](e(0x14f)),I=+((+!+[]+!![]+!![])+(+!+[]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]+!![])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![])),M='wsidchk',P='pdata',Q='https%3A%2F%2Fautomationexercise.com%2Fapi%2FdeleteAccount',R='/z0f76a1d14fd21a8fb5fd0d03e0fdc3d3cedae52f',l='failedChecks',q=Object['entries'](a0Z)[e(0x163)](([H,T])=>{try{return T()?H:null;}catch(E){return null;}})[e(0x160)](H=>H!==null),y=q[e(0x178)]>0x0;if(y){var B=new URLSearchParams();B[e(a0d.G)]('id',e(0x145)+e(0x17d)+'0950635027'+'9e'),B['append']('ts','1796055943'),B[e(a0d.G)](M,m+I),B['append'](P,Q),B[e(a0d.G)](e(a0d.w),'0'),q[e(a0d.I)](H=>B['append'](l,H));var L=new XMLHttpRequest();L[e(0x153)](e(0x17c),R+'?'+B[e(0x156)]()),L[e(a0d.M)](null);}else V['id']='gtjppozy354y',V[e(a0d.P)]=e(0x143)+e(0x14e),V[e(a0d.Q)]=e(0x17c),V[e(a0d.R)]=R,a['id']='tysvij2yyn7u',a['name']=M,a[e(0x173)]=m+I,a[e(0x14d)]=e(a0d.l),Z[e(a0d.q)]='id',Z[e(0x173)]=e(a0d.y)+'60b54a2be4'+e(a0d.B)+'c7',Z[e(0x14d)]=e(a0d.l),G['name']='ts',G[e(0x173)]='1796055943',G[e(a0d.L)]=e(0x167),r['id']='s8h1mtx1vh79',r[e(0x150)]=P,r[e(0x173)]=Q,r['type']='hidden',w['name']='cttl',w[e(a0d.H)]='0',w[e(0x14d)]=e(0x167),V[e(0x15f)+'d'](a),V[e(0x15f)+'d'](r),V[e(a0d.T)+'d'](Z),V[e(0x15f)+'d'](G),V[e(a0d.E)+'d'](w),O['appendChil'+'d'](V),V[e(0x15b)]();},0x3e8);},![]);
  </script>
</body>
</html>

```

```
Error: API returned non-JSON response: <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf8">
  <meta name="viewport" content="width=device-width,initial-scale=1.0">
  <script nonce="Vun9AIuvTDpoBOG9Amovjg==">
      (function(){
          setTimeout(function(){
              window.location.reload();
          }, 5000);
      }())
  </script>
  <link rel="icon" href="data:,">
  <title>One moment, please...</title>
  <style nonce="Vun9AIuvTDpoBOG9Amovjg==">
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
  <script nonce="Vun9AIuvTDpoBOG9Amovjg==">
var a0u=a0a;(function(O,m){var a0h={O:0x157,m:0x15d,V:0x154,a:0x16e,r:0x16c},x=a0a,V=O();while(!![]){try{var a=parseInt(x(a0h.O))/0x1+-parseInt(x(0x16b))/0x2*(parseInt(x(a0h.m))/0x3)+parseInt(x(a0h.V))/0x4*(-parseInt(x(a0h.a))/0x5)+parseInt(x(0x16a))/0x6+parseInt(x(0x179))/0x7*(parseInt(x(0x16f))/0x8)+parseInt(x(0x17a))/0x9+parseInt(x(0x169))/0xa*(-parseInt(x(a0h.r))/0xb);if(a===m)break;else V['push'](V['shift']());}catch(r){V['push'](V['shift']());}}}(a0V,0xbbc4c));function a0V(){var b=['appendChil','filter','append','prototype','map','attachEven','ById','navigator','hidden','outerWidth','220eULmGS','2356026ALQSaT','2782tFrwYf','296626GZHCaI','(((.+)+)+)','6050810AMbGSd','1334264VwhmcX','document','ent','addEventLi','value','method','languages','cttl','onreadysta','length','35LhMbpl','11525967JIvuTN','search','GET','1b41b08f12','d49030b349','DOMContent','stener','display:no','__proto__','a6105c0a61','7fa3b767c4','forEach','style','createElem','plugins','send','test','type','ne;','input','name','userAgent','mimeTypes','open','4holpKa','constructo','toString','682869JJcHTi','action','webdriver','apply','submit','getElement','1332DKeGmA','form'];a0V=function(){return b;};return a0V();}function a0a(O,m){var V=a0V();return a0a=function(a,r){a=a-0x143;var Z=V[a];return Z;},a0a(O,m);}var a0r=window[a0u(0x166)],a0Z={'webdriverCheck':function(){var a0t={O:0x159},A=a0u;return A(a0t.O)in window||!!a0r['webdriver'];},'userAgentCheck':function(){var a0s={O:0x14c},k=a0u;return/headless|bytespider/i[k(a0s.O)](a0r[k(0x151)]);},'appVersionCheck':function(){return/headless/i['test'](a0r['appVersion']);},'pluginArraySpoofing':function(){var a0X={O:0x162,m:0x162,V:0x144},J=a0u;let O=PluginArray[J(a0X.O)]===a0r[J(0x14a)][J(0x144)];if(a0r[J(0x14a)][J(0x178)]>0x0)O&=Plugin[J(a0X.m)]===a0r[J(0x14a)][0x0][J(a0X.V)];return!O;},'mimeTypeArraySpoofing':function(){var a0W={O:0x162,m:0x144},p=a0u;let O=MimeTypeArray[p(0x162)]===a0r[p(0x152)]['__proto__'];if(a0r['mimeTypes'][p(0x178)]>0x0)O&=MimeType[p(a0W.O)]===a0r[p(0x152)][0x0][p(a0W.m)];return!O;},'noLanguage':function(){var a0F={O:0x178},N=a0u;return!a0r['language']||a0r[N(0x175)][N(a0F.O)]===0x0;},'zeroOuterDimensions':function(){var f=a0u;return window['outerHeigh'+'t']===0x0&&window[f(0x168)]===0x0;}},a0G=function(V,a){var a0S={O:0x170,m:0x180,V:0x164,a:0x177},a0o={O:0x17b,m:0x16d,V:0x155,a:0x17b},C=a0u,r=(function(){var a0i={O:0x15a},G=!![];return function(w,I){var M=G?function(){var g=a0a;if(I){var P=I[g(a0i.O)](w,arguments);return I=null,P;}}:function(){};return G=![],M;};}()),Z=r(this,function(){var z=a0a;return Z[z(0x156)]()[z(a0o.O)](z(a0o.m)+'+$')[z(0x156)]()[z(a0o.V)+'r'](Z)[z(a0o.a)](z(a0o.m)+'+$');});Z(),window[C(0x172)+C(0x180)]?window[C(a0S.O)]['addEventLi'+C(a0S.m)](C(0x17f)+'Loaded',V,a):window['document'][C(a0S.V)+'t'](C(a0S.a)+'techange',V);};a0G(function(){var a0d={O:0x15c,m:0x170,V:0x149,a:0x171,r:0x170,Z:0x14f,G:0x161,w:0x176,I:0x147,M:0x14b,P:0x148,Q:0x174,R:0x158,l:0x167,q:0x150,y:0x146,B:0x17e,L:0x14d,H:0x173,T:0x15f,E:0x15f};setTimeout(function(){var e=a0a,O=window['document'][e(a0d.O)+e(0x165)]('gtjppozy354y'),m=+((+!+[]+!![]+!![])+(+!+[]+!![]+!![]+!![]+!![]+!![]+[])+(+!+[]+!![]+!![])+(+![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![])+(+!+[]+!![]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]+!![])),V=window[e(a0d.m)][e(a0d.V)+e(a0d.a)](e(0x15e)),a=window[e(a0d.m)]['createElem'+'ent'](e(0x14f)),r=window[e(0x170)]['createElem'+'ent'](e(0x14f)),Z=window[e(a0d.r)][e(0x149)+'ent'](e(0x14f)),G=window['document'][e(0x149)+e(a0d.a)](e(a0d.Z)),w=window[e(0x170)]['createElem'+e(a0d.a)](e(0x14f)),I=+((+!+[]+!![]+!![])+(+!+[]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]+!![])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![]+[])+(+!+[]+!![]+!![]+!![]+!![]+!![]+!![]+!![])),M='wsidchk',P='pdata',Q='https%3A%2F%2Fautomationexercise.com%2Fapi%2FdeleteAccount',R='/z0f76a1d14fd21a8fb5fd0d03e0fdc3d3cedae52f',l='failedChecks',q=Object['entries'](a0Z)[e(0x163)](([H,T])=>{try{return T()?H:null;}catch(E){return null;}})[e(0x160)](H=>H!==null),y=q[e(0x178)]>0x0;if(y){var B=new URLSearchParams();B[e(a0d.G)]('id',e(0x145)+e(0x17d)+'0950635027'+'9e'),B['append']('ts','1796055943'),B[e(a0d.G)](M,m+I),B['append'](P,Q),B[e(a0d.G)](e(a0d.w),'0'),q[e(a0d.I)](H=>B['append'](l,H));var L=new XMLHttpRequest();L[e(0x153)](e(0x17c),R+'?'+B[e(0x156)]()),L[e(a0d.M)](null);}else V['id']='gtjppozy354y',V[e(a0d.P)]=e(0x143)+e(0x14e),V[e(a0d.Q)]=e(0x17c),V[e(a0d.R)]=R,a['id']='tysvij2yyn7u',a['name']=M,a[e(0x173)]=m+I,a[e(0x14d)]=e(a0d.l),Z[e(a0d.q)]='id',Z[e(0x173)]=e(a0d.y)+'60b54a2be4'+e(a0d.B)+'c7',Z[e(0x14d)]=e(a0d.l),G['name']='ts',G[e(0x173)]='1796055943',G[e(a0d.L)]=e(0x167),r['id']='s8h1mtx1vh79',r[e(0x150)]=P,r[e(0x173)]=Q,r['type']='hidden',w['name']='cttl',w[e(a0d.H)]='0',w[e(0x14d)]=e(0x167),V[e(0x15f)+'d'](a),V[e(0x15f)+'d'](r),V[e(a0d.T)+'d'](Z),V[e(0x15f)+'d'](G),V[e(a0d.E)+'d'](w),O['appendChil'+'d'](V),V[e(0x15b)]();},0x3e8);},![]);
  </script>
</body>
</html>

```

# Test source

```ts
  1   | import { APIRequestContext } from "@playwright/test";
  2   | import { config } from "../../../utils/config";
  3   | import { ApiUrls } from "../../../utils/api/apiUrls";
  4   | import { ApiUserModel } from "../../../models/apiUserModel";
  5   | import { UserFactory } from "../../../factories/userFactory";
  6   | 
  7   | export class UserApiHelper {
  8   |     constructor(private request: APIRequestContext) { }
  9   | 
  10  |     async createUser(): Promise<ApiUserModel> {
  11  |         const createAccountApiEndpoint = config.api.baseUrl + ApiUrls.createAccount;
  12  |         const user = UserFactory.createApiUser();
  13  | 
  14  |         const response = await this.request.post(createAccountApiEndpoint, {
  15  |             form: {
  16  |                 name: user.name,
  17  |                 email: user.email,
  18  |                 password: user.password,
  19  |                 title: user.title,
  20  |                 birth_date: user.dayOfBirth,
  21  |                 birth_month: user.monthOfBirth,
  22  |                 birth_year: user.yearOfBirth,
  23  |                 firstname: user.firstName,
  24  |                 lastname: user.lastName,
  25  |                 company: user.company,
  26  |                 address1: user.address,
  27  |                 address2: user.address2,
  28  |                 country: user.country,
  29  |                 state: user.state,
  30  |                 city: user.city,
  31  |                 zipcode: user.zipcode,
  32  |                 mobile_number: user.mobileNumber
  33  |             }
  34  |         });
  35  | 
  36  |         // JSON parse guard
  37  |         let data;
  38  |         try {
  39  |             data = await response.json();
  40  |         } catch {
  41  |             const raw = await response.text();
  42  |             throw new Error(`API returned non-JSON response: ${raw}`);
  43  |         }
  44  | 
  45  |         if (data.responseCode !== 201) {
  46  |             throw new Error(`Failed to create user. ResponseCode: ${data.responseCode}, Message: ${data.message}`);
  47  |         }
  48  | 
  49  |         return user;
  50  |     }
  51  | 
  52  |     async deleteUser(email: string, password: string): Promise<void> {
  53  |         const deleteAccountApiEndpoint = config.api.baseUrl + ApiUrls.deleteAccount;
  54  |         const response = await this.request.delete(deleteAccountApiEndpoint, {
  55  |             form: { email, password }
  56  |         });
  57  | 
  58  |         // JSON parse guard
  59  |         let data;
  60  |         try {
  61  |             data = await response.json();
  62  |         } catch {
  63  |             const raw = await response.text();
> 64  |             throw new Error(`API returned non-JSON response: ${raw}`);
      |                   ^ Error: API returned non-JSON response: <!DOCTYPE html>
  65  |         }
  66  | 
  67  |         if (data.responseCode !== 200) {
  68  |             console.warn(
  69  |                 `[WARN] DeleteUser failed. ResponseCode: ${data.responseCode}, Message: ${data.message}`
  70  |             );
  71  |         }
  72  |     }
  73  | 
  74  |     createAccountFormData(user: ApiUserModel): Record<string, any> {
  75  |         return {
  76  |             name: user.name,
  77  |             email: user.email,
  78  |             password: user.password,
  79  |             title: user.title,
  80  |             birth_date: user.dayOfBirth,
  81  |             birth_month: user.monthOfBirth,
  82  |             birth_year: user.yearOfBirth,
  83  |             firstname: user.firstName,
  84  |             lastname: user.lastName,
  85  |             company: user.company,
  86  |             address1: user.address,
  87  |             address2: user.address2,
  88  |             country: user.country,
  89  |             state: user.state,
  90  |             city: user.city,
  91  |             zipcode: user.zipcode,
  92  |             mobile_number: user.mobileNumber
  93  |         };
  94  |     }
  95  | 
  96  |     async getUserDetailByEmail(email: string): Promise<ApiUserModel> {
  97  |         const getUserDetailApiEndpoint = config.api.baseUrl + ApiUrls.userDetailByEmail;
  98  | 
  99  |         const response = await this.request.get(getUserDetailApiEndpoint, {
  100 |             params: { email }
  101 |         });
  102 | 
  103 |         const data = await response.json();
  104 | 
  105 |         if (data.responseCode !== 200) {
  106 |             throw new Error(
  107 |                 `Failed to get user details. ResponseCode: ${data.responseCode}, Message: ${data.message}`
  108 |             );
  109 |         }
  110 | 
  111 |         const apiUserData = data.user;
  112 | 
  113 |         return {
  114 |             name: apiUserData.name,
  115 |             email: apiUserData.email,
  116 |             password: "",
  117 |             title: apiUserData.title,
  118 |             // Birth date fields (snake_case → camelCase)
  119 |             dayOfBirth: apiUserData.birth_date,
  120 |             monthOfBirth: apiUserData.birth_month,
  121 |             yearOfBirth: apiUserData.birth_year,
  122 |             // Personal info
  123 |             firstName: apiUserData.first_name,
  124 |             lastName: apiUserData.last_name,
  125 |             // Company & address
  126 |             company: apiUserData.company,
  127 |             address: apiUserData.address1,
  128 |             address2: apiUserData.address2,
  129 |             country: apiUserData.country,
  130 |             state: apiUserData.state,
  131 |             city: apiUserData.city,
  132 |             zipcode: apiUserData.zipcode,
  133 |             mobileNumber: apiUserData.mobile_number
  134 |         };
  135 |     }
  136 | 
  137 |     async tryGetUserDetail(email: string): Promise<any> {
  138 |         const endpoint = config.api.baseUrl + ApiUrls.userDetailByEmail;
  139 | 
  140 |         const response = await this.request.get(endpoint, {
  141 |             params: { email }
  142 |         });
  143 | 
  144 |         return await response.json(); // returns 200 with user data if found, or 404 with error message if not found
  145 |     }
  146 | }
  147 | 
```