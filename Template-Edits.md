MyAlerts requires a few templates which are not yet automated. Here they are:

# headerinclude

Add the following to the bottom:

`<script type="text/javascript" src="http://code.jquery.com/jquery-1.7.2.min.js"></script>
<script type="text/javascript" src="{$mybb->settings['bburl']}/jscripts/myalerts.js"></script>`

# header

Add the following right at the top:

`{{myalertsModal}}`

# header_welcomeblock_member

Add the following wherever the icon should show:

`<a href="{$mybb->settings['bburl']}/misc.php?action=myalerts" class="unreadAlerts" id="alertsModal" name="modal">{$mybb->user['unreadAlerts']}</a>`

# global.css

Add the following to the bottom:

`#mask{
    background:rgb(0,0,0);
    position:absolute;
    top:0;
    left:0;
    z-index:999;
    display:none;
}

.modalBox{
    position: fixed;
    width:440px;
    display:none;
    z-index:1000;
    background:#ffffff;
    -webkit-border-radius:5px;
    -moz-border-radius:5px;
    border-radius:5px;
    text-align:left;
}
    .modalBox .thead{
        font-weight:bold;
        padding:3px 6px;
        -webkit-border-radius:5px 5px 0 0;
        -moz-border-radius:5px 5px 0 0;
        border-radius:5px 5px 0 0;
    }
    .modalBox .content{
        padding:3px 6px;
        font-size:11px;
    }
        .modalBox .content .alert_row{
            border-bottom:1px solid #bfc0c1;
            padding:3px 0;
        }
        .modalBox .content .alert_row:last-child{
            border-bottom:0;
        }
    .modalBox .foot{
        text-align:right;
        font-size:11px;
        background:#e1e1e1;
        border-top:1px solid #bfc0c1;
        padding:3px 6px;
    }

.unreadAlerts {
    -webkit-border-radius: 4em;
    -moz-border-radius: 4em;
    border-radius: 4em;
    color: #ffffff !important;
    text-shadow: 1px 1px 0 rgb(0,29,47);
    border: 1px solid rgb(0,29,47);
    width: 2em;
    height: 2em;
    line-height:2em;
    vertical-align:middle;
    text-align: center;
    font-size: 11px;
    font-weight: bold;
    display: inline-block;
    background:-webkit-linear-gradient(top, rgb(2,108,177) 0%,rgb(3,84,136) 100%);
    background:-moz-linear-gradient(top, rgb(2,108,177) 0%,rgb(3,84,136) 100%);
    background:-o-linear-gradient(top, rgb(2,108,177) 0%,rgb(3,84,136) 100%);
    background:-ms-linear-gradient(top, rgb(2,108,177) 0%,rgb(3,84,136) 100%);
    background:linear-gradient(top, rgb(2,108,177) 0%,rgb(3,84,136) 100%);
    box-shadow:inset 0 0 0 1px rgba(255, 255, 255, 0.3);
    margin:5px;
    text-decoration:none;
}
    .unreadAlerts:hover,.unreadAlerts:active{
        text-decoration:none;            
    }`