Quartz OA is available as an [OJS Plugin](https://github.com/DecentralizedScience/QuartzOA-OJS-Plugin/wiki/Install-Quartz-OA-OJS-Plugin),

However, you can also install it on your website followiwng these instructions:

## Get the plugin code

* First, visit the last version of the button [here](https://decentralizedscience.github.io/Quartz-platform/)

* Then access its code by typing (Ctrl+U) or right-clicking in the web page and selecting _view source code_

* Finally, **copy the source code** of the button from that webpage: to do it first select all the text (Ctrl+A) and then copy it (Ctrl+C)

The code will look something like this:
```html
<head><link href="[https://DecentralizedScience.github.io/Quartz-platform/static/css/2.3b4d5ca1.chunk.css](view-source:https://decentralizedscience.github.io/Quartz-platform/static/css/2.3b4d5ca1.chunk.css)" rel="stylesheet"><link href="[https://DecentralizedScience.github.io/Quartz-platform/static/css/main.fa93f9a4.chunk.css](view-source:https://decentralizedscience.github.io/Quartz-platform/static/css/main.fa93f9a4.chunk.css)" rel="stylesheet"></head><div id="root"></div><script>!function(e){function t(t){for(var n,u,i=t[0],c=t[1],l=t[2],f=0,s=[];f<i.length;f++)u=i[f],Object.prototype.hasOwnProperty.call(o,u)&&o[u]&&s.push(o[u][0]),o[u]=0;for(n in c)Object.prototype.hasOwnProperty.call(c,n)&&(e[n]=c[n]);for(p&&p(t);s.length;)s.shift()();return a.push.apply(a,l||[]),r()}function r(){for(var e,t=0;t<a.length;t++){for(var r=a[t],n=!0,i=1;i<r.length;i++){var c=r[i];0!==o[c]&&(n=!1)}n&&(a.splice(t--,1),e=u(u.s=r[0]))}return e}var n={},o={1:0},a=[];function u(t){if(n[t])return n[t].exports;var r=n[t]={i:t,l:!1,exports:{}};return e[t].call(r.exports,r,r.exports,u),r.l=!0,r.exports}u.e=function(e){var t=[],r=o[e];if(0!==r)if(r)t.push(r[2]);else{var n=new Promise((function(t,n){r=o[e]=[t,n]}));t.push(r[2]=n);var a,i=document.createElement("script");i.charset="utf-8",i.timeout=120,u.nc&&i.setAttribute("nonce",u.nc),i.src=function(e){return u.p+"static/js/"+({}[e]||e)+"."+{3:"12470523"}[e]+".chunk.js"}(e);var c=new Error;a=function(t){i.onerror=i.onload=null,clearTimeout(l);var r=o[e];if(0!==r){if(r){var n=t&&("load"===t.type?"missing":t.type),a=t&&t.target&&t.target.src;c.message="Loading chunk "+e+" failed.\n("+n+": "+a+")",c.name="ChunkLoadError",c.type=n,c.request=a,r[1](c)}o[e]=void 0}};var l=setTimeout((function(){a({type:"timeout",target:i})}),12e4);i.onerror=i.onload=a,document.head.appendChild(i)}return Promise.all(t)},u.m=e,u.c=n,u.d=function(e,t,r){u.o(e,t)||Object.defineProperty(e,t,{enumerable:!0,get:r})},u.r=function(e){"undefined"!=typeof Symbol&&Symbol.toStringTag&&Object.defineProperty(e,Symbol.toStringTag,{value:"Module"}),Object.defineProperty(e,"__esModule",{value:!0})},u.t=function(e,t){if(1&t&&(e=u(e)),8&t)return e;if(4&t&&"object"==typeof e&&e&&e.__esModule)return e;var r=Object.create(null);if(u.r(r),Object.defineProperty(r,"default",{enumerable:!0,value:e}),2&t&&"string"!=typeof e)for(var n in e)u.d(r,n,function(t){return e[t]}.bind(null,n));return r},u.n=function(e){var t=e&&e.__esModule?function(){return e.default}:function(){return e};return u.d(t,"a",t),t},u.o=function(e,t){return Object.prototype.hasOwnProperty.call(e,t)},u.p="https://DecentralizedScience.github.io/Quartz-platform/",u.oe=function(e){throw console.error(e),e};var i=this["webpackJsonpreact-paypal"]=this["webpackJsonpreact-paypal"]||[],c=i.push.bind(i);i.push=t,i=i.slice();for(var l=0;l<i.length;l++)t(i[l]);var p=c;r()}([])</script><script src="[https://DecentralizedScience.github.io/Quartz-platform/static/js/2.fff32a1c.chunk.js](view-source:https://decentralizedscience.github.io/Quartz-platform/static/js/2.fff32a1c.chunk.js)"></script><script src="[https://DecentralizedScience.github.io/Quartz-platform/static/js/main.b0a4e801.chunk.js](view-source:https://decentralizedscience.github.io/Quartz-platform/static/js/main.b0a4e801.chunk.js)"></script>
```

Paste this Html code to your website.

## Configure the PayPal and Interledger addresses

To configure the button, you will need the following information:

    * Your PayPal account email, where the PayPal donations will be received.
    * Your Quartz OA ILP Wallet ID. Please request us your ILP Wallet ID by sending us an email to [partners@quartz.to](mailto:partners@quartz.to?subject=Request%20our%20Quartz%20OA%20ILP%20Wallet&body=Hello%20Quartz%20OA%20Team!%0D%0A%0D%0AWe%20want%20to%20request%20an%20ILP%20Wallet%20ID%20for%20our%20Open%20Access%20journal.)

Once this information is ready, copy the following Html code before the button code you pasted in the previous step. Use your own PayPal and ILP Wallet addresses for the configuration to work 

```html
    <data id="QuartzOASettings"
      data-paypal_email="yourpaypal@email.com"
      data-ilp_wallet="yourILPWalletID"
    </data>
```

## Enjoy

That's all you need to install our button. 

## Get help

If you have issues installing the button, write us an email to [partners@quartz.to](mailto:partners@quartz.to)