link: https://ask.dcloud.net.cn/question/64084
<article class="markdown-body">
                                            <p>荟萃了一下社区里的大家的代码，发现是可以取到微信小程序绑定的手机号的，完整代码如下：  </p>
<p>这里面有几个知识点，做过微信公众号开发的同学肯定明白：  </p>
<ol><li>如何从微信后台获取jscode  </li>
<li>通过APPID + SECRET + jscode 三个参数访问 https://api.weixin.qq.com/sns/jscode2session 换取session_key;  </li>
<li>getPhoneNumber函数,如果用户同意授权，得到encryptedData和iv;  </li>
<li>通过微信官方的WXBizDataCrypt，用手中的APPID和session_key，解密encryptedData，得到手机号，拿到UserInfo和OpenId的方法类似  </li>
</ol><p>总结一下：首先得到jscode =&gt; 然后得到session_key =&gt; 拿到encryptedData和iv =&gt; 解密出 UserInfo或者手机号  </p>
<pre><a class="btn" data-clipboard-snippet="" data-toggle="popover" data-placement="bottom" data-content="" data-original-title="" title="" target="_blank">复制代码</a><code class="language-javascript hljs">&lt;template&gt;    
    <span class="xml"><span class="hljs-tag">&lt;<span class="hljs-name">view</span>&gt;</span>    
        <span class="hljs-comment">&lt;!-- bindgetphonenumber --&gt;</span>    
        <span class="hljs-comment">&lt;!-- &lt;button type="primary" open-type="getUserInfo" @getuserinfo="getUserInfo" withCredentials="true"&gt;微信登录&lt;/button&gt;  --&gt;</span>  
        <span class="hljs-tag">&lt;<span class="hljs-name">button</span> <span class="hljs-attr">open-type</span>=<span class="hljs-string">"getPhoneNumber"</span> @<span class="hljs-attr">getphonenumber</span>=<span class="hljs-string">"getPhoneNumber"</span>&gt;</span>获取电话号码<span class="hljs-tag">&lt;/<span class="hljs-name">button</span>&gt;</span>    

    <span class="hljs-tag">&lt;/<span class="hljs-name">view</span>&gt;</span></span>    
&lt;<span class="hljs-regexp">/template&gt;    

&lt;script&gt;    

    /</span><span class="hljs-regexp">/微信提供的解密函数，请修改为你自己的路径  
    var WXBizDataCrypt = require('@/</span>pages/login/WXBizDataCrypt.js<span class="hljs-string">');  

    export default {    
        data() {    
            return {    
                login_code : '</span><span class="hljs-string">',  
            };    
        },    
        onLoad: function() {  

            var that = this;  
            uni.login({    
                success: function(res) {    

                    // 获取code    
                    console.log(JSON.stringify(res));  
                    //{"errMsg":"login:ok","code":"071JIp1t1pv马赛克t1Ran1t1JIp1l"}  

                    that.login_code = res.code;  
                }  
            });  

        },  

        methods: {  

            getPhoneNumber: function(e) {    
                console.log(e);    
                if (e.detail.errMsg == '</span>getPhoneNumber:fail user deny<span class="hljs-string">') {    
                    console.log('</span>用户拒绝提供手机号<span class="hljs-string">');  
                } else {    
                    console.log('</span>用户同意提供手机号<span class="hljs-string">');  

                    console.log(JSON.stringify(e.detail.encryptedData));    
                    console.log(JSON.stringify(e.detail.iv));   

                    var encryptedData = e.detail.encryptedData;  
                    var iv = e.detail.iv;  

                    ////////////////////////////////////////////////////////////////////////////////  
                    //定义在根目录下的main.js里  
                    //Vue.prototype.APPID                           = '</span>wxb1a马赛克<span class="hljs-number">2</span>bfc90a<span class="hljs-string">';  
                    //Vue.prototype.SECRET                          = '</span>b3ae36758马赛克dbe146d9acd81d<span class="hljs-string">';  
                    //Vue.prototype.WX_AUTH_URL                     = '</span>https:<span class="hljs-comment">//api.weixin.qq.com/sns/jscode2session';  </span>

                    <span class="hljs-keyword">var</span> JSCODE = <span class="hljs-keyword">this</span>.login_code;  
                    <span class="hljs-keyword">var</span> APPID = <span class="hljs-keyword">this</span>.APPID;  
                    <span class="hljs-keyword">var</span> SECRET = <span class="hljs-keyword">this</span>.SECRET;  
                    <span class="hljs-keyword">var</span> wx_author_url = <span class="hljs-keyword">this</span>.WX_AUTH_URL + <span class="hljs-string">'?appid='</span> + APPID + <span class="hljs-string">'&amp;secret='</span> + SECRET + <span class="hljs-string">'&amp;js_code='</span> + JSCODE + <span class="hljs-string">'&amp;grant_type=authorization_code'</span>;  

                    uni.request({  
                        <span class="hljs-attr">url</span> : wx_author_url,  
                        success(re){  
                            <span class="hljs-built_in">console</span>.log( <span class="hljs-string">'session_key:'</span> + re.data.session_key );  

                            <span class="hljs-keyword">var</span> appId = APPID;  
                            <span class="hljs-keyword">var</span> sessionKey = re.data.session_key;  

                            <span class="hljs-keyword">var</span> pc = <span class="hljs-keyword">new</span> WXBizDataCrypt(appId, sessionKey);  
                            <span class="hljs-keyword">var</span> data = pc.decryptData(encryptedData, iv);  

                            <span class="hljs-built_in">console</span>.log(<span class="hljs-string">'-------------------&gt;'</span>);  
                            <span class="hljs-built_in">console</span>.log(<span class="hljs-string">'解密后 data: '</span>, data);  
                            <span class="hljs-comment">// console.log('解密后 data: ', JSON.stringify(data));  </span>
                            <span class="hljs-comment">/*  
                                {  
                                    "phoneNumber": "139马赛克9490",  
                                    "purePhoneNumber": "139马赛克9490",  
                                    "countryCode": "86",  
                                    "watermark": {  
                                        "timestamp": 1560577589,  
                                        "appid": "wxb1a马赛克12bfc90a"  
                                    }  
                                }  
                            */</span>  
                            <span class="hljs-built_in">console</span>.log(<span class="hljs-string">'-------------------&gt;'</span>);  

                        }  
                    });  
                    <span class="hljs-comment">////////////////////////////////////////////////////////////////////////////////  </span>

                }    

            },  

            <span class="hljs-comment">/*  
            getUserInfo: function(loginType, cb) {    
                var that = this    
                if (this.globalData.userInfo) {    
                    typeof cb == "function" &amp;&amp; cb(this.globalData.userInfo, true);    
                } else {  

                    //1.调用登录接口    
                    wx.login({    
                        success: function() {    

                            wx.getUserInfo({    
                                success: function(res) {    
                                    that.globalData.userInfo = res.userInfo;    
                                    typeof cb == "function" &amp;&amp; cb(that.globalData.userInfo, true);    
                                },    
                                fail: function() {    

                                    //2.第一次登陆不强制授权，直接返回    
                                    if (loginType == 0) {    
                                        typeof cb == "function" &amp;&amp; cb(that.globalData.userInfo, false);    
                                    } else {    

                                        //3.授权友好提示    
                                        wx.showModal({    
                                            title: '提示',    
                                            content: "您还未授权登陆，部分功能将不能使用，是否重新授权？",    
                                            showCancel: true,    
                                            cancelText: "否",    
                                            confirmText: "是",    
                                            success: function(res) {    

                                                //4.确认授权调用wx.openSetting    
                                                if (res.confirm) {    
                                                    if (wx.openSetting) { //当前微信的版本 ，是否支持openSetting    
                                                        wx.openSetting({    
                                                            success: (res) =&gt; {    
                                                                if (res.authSetting["scope.userInfo"]) { //如果用户重新同意了授权登录    

                                                                    wx.getUserInfo({    
                                                                        success: function(res) {    
                                                                            that.globalData.userInfo = res.userInfo;    
                                                                            typeof cb == "function" &amp;&amp; cb(that.globalData.userInfo, true);    
                                                                        }    
                                                                    })    
                                                                } else { //用户还是拒绝    
                                                                    typeof cb == "function" &amp;&amp; cb(that.globalData.userInfo, false);    
                                                                }    
                                                            },    
                                                            fail: function() { //调用失败，授权登录不成功    
                                                                typeof cb == "function" &amp;&amp; cb(that.globalData.userInfo, false);    
                                                            }    
                                                        })    
                                                    } else {    
                                                        typeof cb == "function" &amp;&amp; cb(that.globalData.userInfo, false);    
                                                    }    
                                                } else {    
                                                    typeof cb == "function" &amp;&amp; cb(that.globalData.userInfo, false);    
                                                }    
                                            },  

                                        })    
                                    }  

                                }    
                            })    
                        }    
                    })    
                }  

            }  
            */</span>    
        }    
    }    
&lt;<span class="hljs-regexp">/script&gt;    

&lt;style&gt;    

&lt;/</span>style&gt;  </code></pre>                                        </article>
WXBizDataCrypt.zip
以上实现，技术上是没问题的，确实获取到了手机号码和OpenId，但是只适合用于调试模式，，因为微信小程序有域名白名单机制，而微信自身的api.weixin.qq.com不在合法域名内，详见微信官方的文档：https://developers.weixin.qq.com/miniprogram/dev/framework/ability/network.html ；小程序作为客户端，确实存放AppId和SECRET是不合适的，有安全隐患，微信官方的建议是，这部分代码应该放在服务器端，首先在【客户端】得到jscode =>发送到【服务器端】 ，【服务器端】得到session_key发送给【客户端】 =>【客户端】 拿到encryptedData和iv => 解密出 UserInfo或者手机号

上面的代码仅供测试使用，开发版没有任何问题，弄懂了原理之后，在实际项目中，我是把访问https://api.weixin.qq.com/sns/jscode2session 通过jscode获取session_key的操作放在了后台，然后把session_key返回到手机端，再加上app_id，用WXBizDataCrypt获取了手机号或用户的完整信息