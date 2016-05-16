<!DOCTYPE html>
<html lang="zn-CN">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="Cache-Control" content="no-cache" />
    <meta http-equiv="x-ua-compatible" content="IE=edge" >
    <title>erShiShopping</title>
    <meta name="viewport" content="width=device-width,initial-scale=1" >
    <link href="style/bootstrap.min.css" rel="stylesheet" type="text/css" />
    <link href="style/index.css" rel="stylesheet" type="text/css" />
    <script src="script/jquery-1.11.3.min.js"></script>
    <!-- HTML5 shim and Respond.js for IE8 support of HTML5 elements and media queries -->
    <!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
    <!--[if lt ie 9]>
    <script src="script/html5shiv.min.js"></script>
    <script src="script/respond.min.js"></script>
    <![endif]-->
</head>
<body>
<div class="container-fluid">
    <div id="sitenav">
        <p>
            <a href="index.html">首页</a>
            <b>欢迎访问erhsiShopping</b>
            <a href="account.html" id="user"></a>
            <a href="#" id="quit">退出</a>
            <a data-toggle="modal" href="#login">登录</a>
            <a data-toggle="modal" href="#register">注册</a>
        </p>
        <!-- Modal -->
        <div class="modal fade" id="login" tabindex="-1" role="dialog" aria-labelledby="myModalLabel">
            <div class="modal-dialog" role="document">
                <div class="modal-content">
                    <div class="modal-header">
                        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button>
                        <img src="images/logo.gif" alt="logo" />
                    </div>
                    <div class="modal-body">
                        <h4>账户登录</h4>
                        <div class="form-group">
                            <div class="input-group">
                                <span class="input-group-addon"><span class="glyphicon glyphicon-user"></span></span>
                                <input type="text" class="form-control" name="username" placeholder="输入用户名" />
                            </div>
                        </div>
                        <div class="form-group">
                            <div class="input-group">
                                <span class="input-group-addon"><span class="glyphicon glyphicon-lock"></span></span>
                                <input type="password" class="form-control" name="password" placeholder="输入密码" />
                            </div>
                        </div>
                        <div class="tips"></div>
                        <div><a href="#register">免费注册</a></div>
                    </div>
                    <div class="modal-footer">
                        <input type="checkbox" id="remember" >记住密码一周
                        <button type="button" class="btn btn-default">登录</button>
                    </div>
                </div>
            </div>
        </div>
        <!-- Modal -->
        <div class="modal fade" id="register" tabindex="-1" role="dialog" aria-labelledby="myModalLabel">
            <div class="modal-dialog" role="document">
                <div class="modal-content">
                    <div class="modal-header">
                        <button type="button" class="close" data-dismiss="modal" aria-label="Close"><span aria-hidden="true">&times;</span></button>
                        <img src="images/logo.gif" alt="logo" />
                    </div>
                    <div class="modal-body">
                        <h4>账户注册</h4>
                        <form class="form-horizontal">
                            <div class="form-group">
                                <label class="col-xs-2 control-label"><span class="requireIcon">*</span>用户名</label>
                                <div class="col-xs-10">
                                    <input name="username" type="text" class="form-control" placeholder="输入用户名最多6个字符" required="required" maxlength="6" />
                                </div>
                            </div>

                            <div class="form-group">
                                <label class="col-xs-2 control-label"><span class="requireIcon">*</span>密码</label>
                                <div class="col-xs-10">
                                    <input id="password" type="password" class="form-control" placeholder="输入密码最多20个字符" required="required" maxlength="20" />
                                </div>
                            </div>

                            <div class="form-group">
                                <label class="col-xs-2 control-label"><span class="requireIcon">*</span>确认密码</label>
                                <div class="col-xs-10">
                                    <input name="passwordagain" type="password" class="form-control"  placeholder="确认密码" required="required" />
                                    <div class="tips"></div>
                                </div>
                            </div>

                            <div class="form-group">
                                <label class="col-xs-2 control-label"><span class="requireIcon">*</span>地址</label>
                                <div class="col-xs-10">
                                    <input type="text" class="form-control" name="address" placeholder="格式例如:西二,427" required="required" />
                                </div>
                            </div>

                            <div class="form-group">
                                <label class="col-xs-2 control-label"><span class="requireIcon">*</span>联系方式</label>
                                <div class="col-xs-10">
                                    <div class="col-xs-6">
                                        <select class="form-control" name="contact">
                                            <option selected="selected" value="手机">手机</option>
                                            <option value="QQ">QQ</option>
                                            <option value="微信">微信</option>
                                        </select>
                                    </div>
                                    <div class="col-xs-6">
                                        <input type="text" class="form-control" name="contact" placeholder="输入与选择对应的联系方式" required="required" />
                                    </div>
                                </div>
                            </div>
                            <div class="form-group">
                                <div class="col-sm-offset-2 col-sm-10">
                                    <button type="submit" class="btn btn-default">注册</button>
                                    <span class="tips"></span>
                                </div>
                            </div>

                        </form>
                    </div>
                </div>
            </div>
        </div>

        <ul id="account">
            <li><a href="account.html#baseInfo">个人信息</a></li>
            <li><a href="account.html#chatInfo">我的购物车</a></li>
            <li><a href="account.html#proInfo">我的商品管理</a></li>
        </ul>
    </div>
    <div id="header">
        <img src="images/logo.gif" alt="logo">
        <form id="search" action="list.html" method="get">
            <div class="input-group">
                <input type="text" class="form-control" placeholder="搜索卖家名" />
                <span class="input-group-btn">
                    <button class="btn btn-info" type="submit">全站搜</button>
                </span>
            </div>
        </form>
    </div>
    <div id="content">
        <div id="content-nav" class="list">
            <h4>商品分类</h4>
            <ul>
                <li>
                    书籍
                    <div class="content-sub-nav">
                        <div class="sub-nav-title">考试教辅</div>
                        <div class="sub-nav-content" data-tid="1">
                            <a href="list.html?type=1101">计算机二级</a>
                            <a href="list.html?type=1102">计算机三级</a>
                            <a href="list.html?type=1103">英语四、六级</a>
                            <a href="list.html?type=1104">教师资格证用书</a>
                            <a href="list.html?type=1105">考研用书</a>
                            <a href="list.html?type=1106">公务员用书</a>
                        </div>
                        <div class="sub-nav-title">大学教材</div>
                        <div class="sub-nav-content" data-tid="2">
                            <a href="list.html?type=1201">计算机学院</a>
                            <a href="list.html?type=1202">文学院</a>
                            <a href="list.html?type=1203">外国语学院</a>
                            <a href="list.html?type=1204">物电系</a>
                            <a href="list.html?type=1205">化生学院</a>
                            <a href="list.html?type=1206">数学与统计学院</a>
                            <a href="list.html?type=1207">经管系</a>
                            <a href="list.html?type=1208">马克思学院</a>
                            <a href="list.html?type=1209">艺术学院</a>
                            <a href="list.html?type=1210">音乐学院</a>
                        </div>
                        <div class="sub-nav-title">课外书籍</div>
                        <div class="sub-nav-content" data-tid="3">
                            <a href="list.html?type=1301">长篇小说</a>
                            <a href="list.html?type=1302">传记</a>
                            <a href="list.html?type=1303">外国文学</a>
                            <a href="list.html?type=1304">散文</a>
                            <a href="list.html?type=1305">期刊</a>
                            <a href="list.html?type=1306">杂志</a>
                            <a href="list.html?type=1307">短篇小说</a>
                            <a href="list.html?type=1308">史学类</a>
                        </div>
                    </div>
                </li>
                <li>
                    女装
                    <div class="content-sub-nav">
                        <div class="sub-nav-title">女士上装</div>
                        <div class="sub-nav-content" data-tid="4">
                            <a href="list.html?type=2101">长袖</a>
                            <a href="list.html?type=2102">短袖</a>
                            <a href="list.html?type=2103">薄外套</a>
                            <a href="list.html?type=2104">棉袄</a>
                            <a href="list.html?type=2105">吊带背心</a>
                            <a href="list.html?type=2106">小西装</a>
                            <a href="list.html?type=2107">毛衣/针织衫</a>
                            <a href="list.html?type=2108">卫衣</a>
                        </div>
                        <div class="sub-nav-title">女士下装</div>
                        <div class="sub-nav-content" data-tid="5">
                            <a href="list.html?type=2201">休闲裤</a>
                            <a href="list.html?type=2202">牛仔裤</a>
                            <a href="list.html?type=2203">打底裤</a>
                            <a href="list.html?type=2204">短裤</a>
                            <a href="list.html?type=2205">小脚裤</a>
                            <a href="list.html?type=2206">背带裤</a>
                            <a href="list.html?type=2207">西装裤</a>
                        </div>
                        <div class="sub-nav-title">女士套装</div>
                        <div class="sub-nav-content" data-tid="6">
                            <a href="list.html?type=2301">休闲套装</a>
                            <a href="list.html?type=2302">职业套装</a>
                            <a href="list.html?type=2303">时尚气质套装</a>
                        </div>
                        <div class="sub-nav-title">女士裙装</div>
                        <div class="sub-nav-content" data-tid="7">
                            <a href="list.html?type=2401">蕾丝连衣裙</a>
                            <a href="list.html?type=2402">印花连衣裙</a>
                            <a href="list.html?type=2403">棉麻连衣裙</a>
                            <a href="list.html?type=2404">半身裙</a>
                            <a href="list.html?type=2405">百褶裙</a>
                            <a href="list.html?type=2406">牛仔裙</a>
                            <a href="list.html?type=2407">包臀裙</a>
                        </div>
                    </div>
                </li>
                <li>
                    男装
                    <div class="content-sub-nav">
                        <div class="sub-nav-title">男士上装</div>
                        <div class="sub-nav-content" data-tid="8">
                            <a href="list.html?type=3101">长袖</a>
                            <a href="list.html?type=3102">短袖</a>
                            <a href="list.html?type=3103">针织衫/毛衣</a>
                            <a href="list.html?type=3104">卫衣</a>
                            <a href="list.html?type=3105">西装</a>
                            <a href="list.html?type=3106">POLO衫</a>
                            <a href="list.html?type=3107">棉袄</a>
                            <a href="list.html?type=3108">夹克</a>
                            <a href="list.html?type=3109">背心</a>
                        </div>
                        <div class="sub-nav-title">男士下装</div>
                        <div class="sub-nav-content" data-tid="9">
                            <a href="list.html?type=3201">休闲裤</a>
                            <a href="list.html?type=3202">牛仔裤</a>
                            <a href="list.html?type=3203">9分裤</a>
                            <a href="list.html?type=3204">短裤</a>
                            <a href="list.html?type=3205">小脚裤</a>
                            <a href="list.html?type=3206">运动裤</a>
                            <a href="list.html?type=3207">西装裤</a>
                        </div>
                        <div class="sub-nav-title">男士套装</div>
                        <div class="sub-nav-content" data-tid="10">
                            <a href="list.html?type=3301">休闲套装</a>
                            <a href="list.html?type=3302">职业套装</a>
                            <a href="list.html?type=3303">时尚气质套装</a>
                            <a href="list.html?type=3304">运动套装</a>
                        </div>
                    </div>
                </li>
                <li>
                    女鞋
                    <div class="content-sub-nav">
                        <div class="sub-nav-title">女单鞋</div>
                        <div class="sub-nav-content" data-tid="11">
                            <a href="list.html?type=4101">帆布鞋</a>
                            <a href="list.html?type=4102">高跟鞋</a>
                            <a href="list.html?type=4103">坡跟鞋</a>
                            <a href="list.html?type=4104">平底鞋</a>
                            <a href="list.html?type=4105">乐福鞋</a>
                            <a href="list.html?type=4106">尖头单鞋</a>
                            <a href="list.html?type=4107">深口单鞋</a>
                            <a href="list.html?type=4108">豆豆鞋</a>
                            <a href="list.html?type=4109">鱼嘴单鞋</a>
                            <a href="list.html?type=4110">小白鞋</a>
                            <a href="list.html?type=4111">运动鞋</a>
                            <a href="list.html?type=4112">皮鞋</a>
                            <a href="list.html?type=4113">内增高鞋</a>
                            <a href="list.html?type=4114">防水鞋</a>
                        </div>
                    </div>
                </li>
                <li>
                    男鞋
                    <div class="content-sub-nav">
                        <div class="sub-nav-title">男单鞋</div>
                        <div class="sub-nav-content" data-tid="12">
                            <a href="list.html?type=5101">帆布鞋</a>
                            <a href="list.html?type=5102">乐福鞋</a>
                            <a href="list.html?type=5103">尖头单鞋</a>
                            <a href="list.html?type=5104">深口单鞋</a>
                            <a href="list.html?type=5105">豆豆鞋</a>
                            <a href="list.html?type=5106">鱼嘴单鞋</a>
                            <a href="list.html?type=5107">小白鞋</a>
                            <a href="list.html?type=5108">运动鞋</a>
                            <a href="list.html?type=5109">皮鞋</a>
                            <a href="list.html?type=5110">内增高鞋</a>
                            <a href="list.html?type=5111">防水鞋</a>
                        </div>
                    </div>
                </li>
                <li>
                    饰品
                    <div class="content-sub-nav">
                        <div class="sub-nav-title">小饰品</div>
                        <div class="sub-nav-content" data-tid="13">
                            <a href="list.html?type=6101">手链</a>
                            <a href="list.html?type=6102">项链</a>
                            <a href="list.html?type=6103">戒指</a>
                            <a href="list.html?type=6104">发饰</a>
                            <a href="list.html?type=6105">耳环</a>
                            <a href="list.html?type=6106">胸针</a>
                        </div>
                    </div>
                </li>
                <li>
                    箱包
                    <div class="content-sub-nav">
                        <div class="sub-nav-title">女包</div>
                        <div class="sub-nav-content" data-tid="14">
                            <a href="list.html?type=7101">单肩包</a>
                            <a href="list.html?type=7102">钱包</a>
                            <a href="list.html?type=7103">手提包</a>
                            <a href="list.html?type=7104">化妆包</a>
                            <a href="list.html?type=7105">双肩包</a>
                        </div>
                        <div class="sub-nav-title">男包</div>
                        <div class="sub-nav-content" data-tid="15">
                            <a href="list.html?type=7201">单肩包</a>
                            <a href="list.html?type=7202">钱包</a>
                            <a href="list.html?type=7203">手提包</a>
                            <a href="list.html?type=7204">化妆包</a>
                            <a href="list.html?type=7205">双肩包</a>
                        </div>
                        <div class="sub-nav-title">行李箱</div>
                        <div class="sub-nav-content" data-tid="16">
                            <a href="list.html?type=7301">万向轮箱</a>
                            <a href="list.html?type=7302">皮箱</a>
                            <a href="list.html?type=7303">两轮箱</a>
                        </div>
                    </div>
                </li>
                <li>
                    电器
                    <div class="content-sub-nav">
                        <div class="sub-nav-title">小电器</div>
                        <div class="sub-nav-content" data-tid="17">
                            <a href="list.html?type=8101">电扇</a>
                            <a href="list.html?type=8102">小台灯</a>
                            <a href="list.html?type=8103">手电筒</a>
                            <a href="list.html?type=8104">插排</a>
                        </div>
                    </div>
                </li>
                <li>
                    生活用品
                    <div class="content-sub-nav">
                        <div class="sub-nav-title">生活用品</div>
                        <div class="sub-nav-content" data-tid="18">
                            <a href="list.html?type=9101">蚊帐</a>
                            <a href="list.html?type=9102">小书桌</a>
                            <a href="list.html?type=9103">网线</a>
                            <a href="list.html?type=9104">衣架</a>
                            <a href="list.html?type=9105">撑衣杆</a>
                            <a href="list.html?type=9106">开水瓶</a>
                        </div>
                    </div>
                </li>
            </ul>
        </div>

        <div id="ad">
            <ul>
                <li class="selected" style="background-image: url(images/bg01.jpg)"><a href="item.html" title="二手计算机书籍半价出售" /></a></li>
                <li style="background-image: url(images/20.jpg)"><a href="item.html" title="二手台灯只需5元" /></a></li>
                <li style="background-image: url(images/22.jpg)"><a href="item.html" title="二手完好网线只需2元" /></a></li>
                <li style="background-image: url(images/19.jpg)"><a href="item.html" title="时尚女士长袖50元" /></a></li>
                <li style="background-image: url(images/20.jpg)"><a href="item.html" title="时尚女鞋40元" /></a></li>
                <li style="background-image: url(images/22.jpg)"><a href="item.html" title="二手考研书籍只需20元" /></a></li>
                <li style="background-image: url(images/19.jpg)"><a href="item.html" title="二手教师资格书只需20元" /></a></li>
                <li style="background-image: url(images/20.jpg)"><a href="item.html" title="二手名牌女包只需30元" /></a></li>
                <li style="background-image: url(images/22.jpg)"><a href="item.html" title="二手公务员书籍只需20元" /></a></li>
            </ul>
        </div>

        <div id="ad-description" class="list">
            <h4>最新动态</h4>
            <ul>
                <li class="selected"><a href="item.html">二手计算机书籍半价出售</a></li>
                <li><a href="item.html">二手台灯只需5元</a></li>
                <li><a href="item.html">二手完好网线只需2元</a></li>
                <li><a href="item.html">时尚女士长袖50元</a></li>
                <li><a href="item.html">时尚女鞋40元</a></li>
                <li><a href="item.html">二手考研书籍只需20元</a></li>
                <li><a href="item.html">二手教师资格书只需20元</a></li>
                <li><a href="item.html">二手名牌女包只需30元</a></li>
                <li><a href="item.html">二手公务员书籍只需20元</a></li>
            </ul>
        </div>
    </div>

    <div id="footer">
        <p>Design by littlehour</p>
        <p>Copyright &copy; 2016 littlehour Corporation, All Rights Reserved</p>
    </div>
</div>

<script src="script/bootstrap.min.js"></script>
<script src="script/jquery.cookie.js"></script>
<script src="script/global.js"></script>
<script src="script/index.js"></script>
</body>
</html>