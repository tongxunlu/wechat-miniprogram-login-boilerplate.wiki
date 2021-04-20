link：https://blog.csdn.net/dong_warm/article/details/108108427
<article class="baidu_pl">
        <div id="article_content" class="article_content clearfix">
        <link rel="stylesheet" href="https://csdnimg.cn/release/blogv2/dist/mdeditor/css/editerView/ck_htmledit_views-b5506197d8.css">
                <div id="content_views" class="htmledit_views">
                    <h3><a name="t0"></a><a name="t0"></a><strong>1.操作流程</strong></h3> 
<p>①点击登录按钮，实现微信授权。</p> 
<p>②授权允许后弹出绑定手机号授权。</p> 
<p>③手机号授权成功后，跳转回登录界面。</p> 
<h3><a name="t1"></a><a name="t1"></a><strong>2.逻辑流程</strong></h3> 
<p>①登录之前自动加载出微信的code。</p> 
<p>②微信登录后，将获取的微信信息（昵称、头像等）以及后台算出的openid、unionid等保存/更新到数据库的会员表中，并返回算出的session_key+会员信息。</p> 
<p>③判断会员信息中手机号是否为空。如果手机号为空，获取手机号授权；否则返回登录界面。</p> 
<p>④获取手机号授权，允许后在后台解密。得到手机号。更新数据库中会员表的手机号。</p> 
<p>----------------------------------------------------------------------------------------------------------------------------</p> 
<p>&nbsp;</p> 
<h3><a name="t2"></a><a name="t2"></a><strong>3.相关参数/组件/api</strong></h3> 
<p>&nbsp;</p> 
<p><strong>①开放接口-登录（<a href="https://developers.weixin.qq.com/miniprogram/dev/api/open-api/login/wx.login.html">wx.login</a>）</strong></p> 
<p><span style="color:#3399ea;">功能：</span>调用接口获取登录凭证（code）</p> 
<p><span style="color:#3399ea;">微信官方文档：</span><a href="https://developers.weixin.qq.com/miniprogram/dev/api/open-api/login/wx.login.html">https://developers.weixin.qq.com/miniprogram/dev/api/open-api/login/wx.login.html</a></p> 
<p><span style="color:#3399ea;">object.success 回调函数：</span>code--用户登录凭证，有效期5分钟，每次登录都会更新，需要在服务器后台调用&nbsp;<a href="https://developers.weixin.qq.com/miniprogram/dev/api-backend/open-api/login/auth.code2Session.html">auth.code2Session</a>，使用 code 换取 openid 和 session_key 等信息。</p> 
<p><span style="color:#3399ea;">注意：</span><a href="https://developers.weixin.qq.com/miniprogram/dev/api-backend/open-api/login/auth.code2Session.html">auth.code2Session</a>的使用在本文档后边。</p> 
<p>&nbsp;</p> 
<p><strong>②微信授权-授权弹窗（wx.getSetting）</strong></p> 
<p><span style="color:#7c79e5;">功能：</span>获取用户当前的授权状态。</p> 
<p><span style="color:#7c79e5;">微信官方文档：</span><a href="https://developers.weixin.qq.com/miniprogram/dev/framework/open-ability/authorize.html">https://developers.weixin.qq.com/miniprogram/dev/framework/open-ability/authorize.html</a></p> 
<p><span style="color:#7c79e5;">scope 列表：</span>用户信息（<a href="https://developers.weixin.qq.com/miniprogram/dev/api/open-api/user-info/wx.getUserInfo.html">wx.getUserInfo</a>）、地理位置（<a href="https://developers.weixin.qq.com/miniprogram/dev/api/location/wx.getLocation.html">wx.getLocation</a>,&nbsp;<a href="https://developers.weixin.qq.com/miniprogram/dev/api/location/wx.chooseLocation.html">wx.chooseLocation</a>）等，更多可在微信官方文档中查看。此处用到用户信息。</p> 
<p>&nbsp;</p> 
<p><strong>③开放接口-用户信息（wx.getUserInfo）</strong></p> 
<p><span style="color:#e579b6;">功能：</span>获取用户信息</p> 
<p><span style="color:#e579b6;">微信官方文档：</span><a href="https://developers.weixin.qq.com/miniprogram/dev/api/open-api/user-info/wx.getUserInfo.html">https://developers.weixin.qq.com/miniprogram/dev/api/open-api/user-info/wx.getUserInfo.html</a></p> 
<p><span style="color:#e579b6;">参数：</span>withCredentials（是否带上登录态信息）、lang（显示用户信息语言，简体中文：zh_CN）等。</p> 
<p><span style="color:#e579b6;">object.success 回调函数：</span>userInfo--对象，用户信息（微信用户昵称、图片url、性别等）；encryptedData--完整用户信息的加密数据；iv--加密算法的初始向量；</p> 
<p><span style="color:#e579b6;">注意：</span>userinfo对象的详细信息参照微信官方文档（<a href="https://developers.weixin.qq.com/miniprogram/dev/api/open-api/user-info/UserInfo.html">https://developers.weixin.qq.com/miniprogram/dev/api/open-api/user-info/UserInfo.html</a>）。</p> 
<p>&nbsp;</p> 
<p><strong>④指南-获取手机号（getPhoneNumber）</strong></p> 
<p><span style="color:#f33b45;">功能：</span>获取微信用户绑定的手机号。需要先调用<a href="https://developers.weixin.qq.com/miniprogram/dev/api/open-api/login/wx.login.html">wx.login</a>，需要用户主动触发才能发起接口，需要通过button触发。</p> 
<p><span style="color:#f33b45;">使用方法：</span></p> 
<pre><code class="language-html hljs xml"><span class="hljs-tag">&lt;<span class="hljs-name">button</span> <span class="hljs-attr">open-type</span>=<span class="hljs-string">"getPhoneNumber"</span> <span class="hljs-attr">bindgetphonenumber</span>=<span class="hljs-string">"getPhoneNumber"</span>&gt;</span><span class="hljs-tag">&lt;/<span class="hljs-name">button</span>&gt;</span></code><div class="hljs-button signin" data-title="登录后复制" data-report-click="{&quot;spm&quot;:&quot;1001.2101.3001.4259&quot;}" onclick="hljs.signin(event)"></div></pre> 
<p><span style="color:#f33b45;">返回参数：</span>encryptedData--完整用户信息的加密数据；iv--加密算法的初始向量；</p> 
<p><span style="color:#f33b45;">加密后得到参数：</span>phoneNumber--用户绑定的手机号。&nbsp;json&nbsp;结构。</p> 
<p><span style="color:#f33b45;">微信官方文档：</span><a href="https://developers.weixin.qq.com/miniprogram/dev/framework/open-ability/getPhoneNumber.html">https://developers.weixin.qq.com/miniprogram/dev/framework/open-ability/getPhoneNumber.html</a></p> 
<p>&nbsp;</p> 
<p></p>
                </div><div><div></div></div>
        </div>
    </article>