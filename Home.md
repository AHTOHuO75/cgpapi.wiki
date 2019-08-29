
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<html><head><title>Python: module cli</title>
</head><body bgcolor="#f0f0f8">

<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="heading">
<tr bgcolor="#7799ee">
<td valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial">&nbsp;<br><big><big><strong>cli</strong></big></big></font></td
><td align=right valign=bottom
><font color="#ffffff" face="helvetica, arial"><a href=".">index</a><br><a href="file:/root/cgpapi/cgpapi/cli.py">/root/cgpapi/cgpapi/cli.py</a></font></td></tr></table>
    <p><tt>#&nbsp;-*-&nbsp;coding:&nbsp;UTF-8&nbsp;-*-</tt></p>
<p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#aa55cc">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial"><big><strong>Modules</strong></big></font></td></tr>
    
<tr><td bgcolor="#aa55cc"><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><table width="100%" summary="list"><tr><td width="25%" valign=top><a href="hashlib.html">hashlib</a><br>
<a href="re.html">re</a><br>
</td><td width="25%" valign=top><a href="socket.html">socket</a><br>
<a href="ssl.html">ssl</a><br>
</td><td width="25%" valign=top><a href="struct.html">struct</a><br>
<a href="sys.html">sys</a><br>
</td><td width="25%" valign=top></td></tr></table></td></tr></table><p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ee77aa">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#ffffff" face="helvetica, arial"><big><strong>Classes</strong></big></font></td></tr>
    
<tr><td bgcolor="#ee77aa"><tt>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%"><dl>
<dt><font face="helvetica, arial"><a href="cli.html#Cli">Cli</a>
</font></dt></dl>
 <p>
<table width="100%" cellspacing=0 cellpadding=2 border=0 summary="section">
<tr bgcolor="#ffc8d8">
<td colspan=3 valign=bottom>&nbsp;<br>
<font color="#000000" face="helvetica, arial"><a name="Cli">class <strong>Cli</strong></a></font></td></tr>
    
<tr><td bgcolor="#ffc8d8"><tt>&nbsp;&nbsp;&nbsp;</tt></td><td>&nbsp;</td>
<td width="100%">Methods defined here:<br>
<dl><dt><a name="Cli-CreateAccount"><strong>CreateAccount</strong></a>(self, account_name, domain_name<font color="#909090">=''</font>, account_settings<font color="#909090">={}</font>, account_type<font color="#909090">=''</font>, account_storage<font color="#909090">=''</font>, legacy<font color="#909090">=False</font>)</dt><dd><tt>Creates&nbsp;Account.<br>
:param&nbsp;account_name:&nbsp;string.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;for&nbsp;Account.<br>
:param&nbsp;account_settings:&nbsp;dict&nbsp;-&nbsp;specifies&nbsp;the&nbsp;initial&nbsp;Account&nbsp;settings.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Account&nbsp;is&nbsp;created&nbsp;using&nbsp;the&nbsp;settings&nbsp;specified&nbsp;in&nbsp;the&nbsp;Account&nbsp;Template&nbsp;for&nbsp;the&nbsp;target&nbsp;Domain.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;the&nbsp;settings&nbsp;parameter&nbsp;is&nbsp;specified,&nbsp;it&nbsp;is&nbsp;used&nbsp;to&nbsp;modify&nbsp;the&nbsp;Template&nbsp;settings.<br>
:param&nbsp;account_type:&nbsp;optional&nbsp;parameter&nbsp;specifies&nbsp;the&nbsp;type&nbsp;of&nbsp;the&nbsp;Account&nbsp;to&nbsp;create.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(MultiMailbox&nbsp;|&nbsp;TextMailbox&nbsp;|&nbsp;MailDirMailbox&nbsp;|&nbsp;SlicedMailbox&nbsp;|&nbsp;AGrade&nbsp;|&nbsp;BGrade&nbsp;|&nbsp;CGrade)<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;no&nbsp;Account&nbsp;type&nbsp;is&nbsp;specified&nbsp;a&nbsp;MultiMailbox-type&nbsp;Account&nbsp;is&nbsp;created.<br>
:param&nbsp;account_storage:&nbsp;optional&nbsp;parameter&nbsp;specifies&nbsp;the&nbsp;"storage&nbsp;mount&nbsp;Point"&nbsp;directory&nbsp;for&nbsp;the&nbsp;Account&nbsp;data<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(the&nbsp;name&nbsp;should&nbsp;be&nbsp;specified&nbsp;without&nbsp;the&nbsp;.mnt&nbsp;suffix).<br>
:param&nbsp;legacy:&nbsp;optional&nbsp;flag&nbsp;tells&nbsp;the&nbsp;system&nbsp;to&nbsp;create&nbsp;an&nbsp;Account&nbsp;with&nbsp;a&nbsp;Legacy&nbsp;(visible&nbsp;for&nbsp;legacy&nbsp;mailers)&nbsp;INBOX.<br>
:return:&nbsp;true.</tt></dd></dl>

<dl><dt><a name="Cli-DeleteAccount"><strong>DeleteAccount</strong></a>(self, account_name, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Deletes&nbsp;target&nbsp;Account.<br>
:param&nbsp;account_name:&nbsp;parameter&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:&nbsp;true.</tt></dd></dl>

<dl><dt><a name="Cli-GetAccountAliases"><strong>GetAccountAliases</strong></a>(self, account_name, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Gets&nbsp;the&nbsp;Account&nbsp;aliases.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:&nbsp;list.</tt></dd></dl>

<dl><dt><a name="Cli-GetAccountEffectiveSettings"><strong>GetAccountEffectiveSettings</strong></a>(self, account_name, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Gets&nbsp;the&nbsp;Account&nbsp;effective&nbsp;settings.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:&nbsp;list.</tt></dd></dl>

<dl><dt><a name="Cli-GetAccountMailRules"><strong>GetAccountMailRules</strong></a>(self, account_name, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Gets&nbsp;the&nbsp;Account&nbsp;incoming&nbsp;mail&nbsp;rules.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:&nbsp;list&nbsp;or&nbsp;dict.</tt></dd></dl>

<dl><dt><a name="Cli-GetAccountSettings"><strong>GetAccountSettings</strong></a>(self, account_name, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Gets&nbsp;the&nbsp;Account&nbsp;settings.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:&nbsp;list.</tt></dd></dl>

<dl><dt><a name="Cli-GetAccountTelnums"><strong>GetAccountTelnums</strong></a>(self, account_name, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Gets&nbsp;the&nbsp;Account&nbsp;telephone&nbsp;numbers.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:&nbsp;list.</tt></dd></dl>

<dl><dt><a name="Cli-ListAccounts"><strong>ListAccounts</strong></a>(self, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Gets&nbsp;list&nbsp;of&nbsp;Accounts&nbsp;in&nbsp;the&nbsp;Domain.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;name&nbsp;of&nbsp;target&nbsp;domain.<br>
:return:&nbsp;dict.</tt></dd></dl>

<dl><dt><a name="Cli-ListDomainObjects"><strong>ListDomainObjects</strong></a>(self, limit, domain_name<font color="#909090">=''</font>, filter<font color="#909090">=''</font>, what<font color="#909090">=''</font>, cookie<font color="#909090">=''</font>)</dt><dd><tt>Gets&nbsp;the&nbsp;list&nbsp;of&nbsp;domain&nbsp;objects.<br>
:param&nbsp;limit:&nbsp;limit&nbsp;of&nbsp;processing&nbsp;object&nbsp;to&nbsp;list(integer).<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;name&nbsp;of&nbsp;target&nbsp;domain.<br>
:param&nbsp;filter:&nbsp;optional&nbsp;parameter&nbsp;specifies&nbsp;a&nbsp;filter&nbsp;string:&nbsp;only&nbsp;objects&nbsp;with&nbsp;names&nbsp;including&nbsp;this&nbsp;string&nbsp;as&nbsp;a&nbsp;substring&nbsp;are&nbsp;listed.<br>
:param&nbsp;what:&nbsp;optionsl&nbsp;keywords&nbsp;specify&nbsp;which&nbsp;Domain&nbsp;objects&nbsp;should&nbsp;be&nbsp;listed(ACCOUNTS,&nbsp;ALIASES,&nbsp;FORWARDERS).<br>
:param&nbsp;cookie:&nbsp;ptional&nbsp;parameter&nbsp;specifies&nbsp;a&nbsp;"cookie"&nbsp;string.<br>
:return:</tt></dd></dl>

<dl><dt><a name="Cli-ListDomainTelnums"><strong>ListDomainTelnums</strong></a>(self, limit, domain_name<font color="#909090">=''</font>, filter<font color="#909090">=''</font>)</dt><dd><tt>Reads&nbsp;Telnum&nbsp;numbers&nbsp;created&nbsp;in&nbsp;the&nbsp;specified&nbsp;Domain.<br>
:param&nbsp;limit:&nbsp;the&nbsp;maximum&nbsp;number&nbsp;of&nbsp;Telnum&nbsp;numbers&nbsp;to&nbsp;return.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;name&nbsp;of&nbsp;target&nbsp;domain.<br>
:param&nbsp;filter:&nbsp;if&nbsp;this&nbsp;optional&nbsp;parameter&nbsp;is&nbsp;specified,&nbsp;only&nbsp;the&nbsp;telnum&nbsp;numbers&nbsp;containing&nbsp;the&nbsp;specified&nbsp;string&nbsp;are&nbsp;returned.<br>
:return:&nbsp;dict.</tt></dd></dl>

<dl><dt><a name="Cli-RenameAccount"><strong>RenameAccount</strong></a>(self, old_account_name, new_account_name, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Renames&nbsp;target&nbsp;Account.<br>
:param&nbsp;old_account_name:&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;new_account_name:&nbsp;new&nbsp;Account&nbsp;name.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:&nbsp;true.</tt></dd></dl>

<dl><dt><a name="Cli-SetAccountAliases"><strong>SetAccountAliases</strong></a>(self, account_name, new_aliases, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Sets&nbsp;the&nbsp;Account&nbsp;aliases.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;new_aliases:&nbsp;list.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:</tt></dd></dl>

<dl><dt><a name="Cli-SetAccountMailRules"><strong>SetAccountMailRules</strong></a>(self, account_name, new_mailrules, domain_name<font color="#909090">=''</font>)</dt><dd><tt>In&nbsp;progress.&nbsp;Need&nbsp;to&nbsp;convert&nbsp;to&nbsp;convenient&nbsp;dict.</tt></dd></dl>

<dl><dt><a name="Cli-SetAccountPassword"><strong>SetAccountPassword</strong></a>(self, account_name, new_password, domain_name<font color="#909090">=''</font>, check<font color="#909090">=False</font>, method<font color="#909090">=''</font>)</dt><dd><tt>Sets&nbsp;or&nbsp;updates&nbsp;the&nbsp;Account&nbsp;password.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;new_password:&nbsp;string&nbsp;specifies&nbsp;the&nbsp;new&nbsp;Account&nbsp;password.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The&nbsp;new&nbsp;password&nbsp;will&nbsp;be&nbsp;stored&nbsp;using&nbsp;the&nbsp;effective&nbsp;Password&nbsp;Encryption&nbsp;setting&nbsp;of&nbsp;the&nbsp;target&nbsp;Account.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:param&nbsp;check:&nbsp;optional&nbsp;boolean&nbsp;parameter&nbsp;with&nbsp;default&nbsp;value&nbsp;"false".<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Any&nbsp;user&nbsp;can&nbsp;modify&nbsp;her&nbsp;own&nbsp;Account&nbsp;password.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In&nbsp;this&nbsp;case,&nbsp;or&nbsp;when&nbsp;the&nbsp;check&nbsp;is&nbsp;true&nbsp;,&nbsp;the&nbsp;operation&nbsp;succeeds&nbsp;only&nbsp;if&nbsp;the&nbsp;the&nbsp;supplied&nbsp;password<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;matches&nbsp;the&nbsp;size&nbsp;and&nbsp;complexity&nbsp;restrictions&nbsp;and&nbsp;the&nbsp;Account&nbsp;CanModifyPassword&nbsp;effective&nbsp;Setting&nbsp;is&nbsp;enabled.<br>
:param&nbsp;method:&nbsp;optional&nbsp;string&nbsp;parameter&nbsp;specifies&nbsp;the&nbsp;Account&nbsp;Access&nbsp;Mode.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;this&nbsp;mode&nbsp;is&nbsp;"SIP",&nbsp;the&nbsp;the&nbsp;Alternative&nbsp;SIP&nbsp;Password&nbsp;Setting&nbsp;is&nbsp;modified,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if&nbsp;this&nbsp;mode&nbsp;is&nbsp;RADIUS,&nbsp;then&nbsp;the&nbsp;Alternative&nbsp;RADIUS&nbsp;Password&nbsp;Setting&nbsp;is&nbsp;modified.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;In&nbsp;all&nbsp;other&nbsp;cases,&nbsp;the&nbsp;CommuniGate&nbsp;Password&nbsp;setting&nbsp;is&nbsp;modified.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The&nbsp;new&nbsp;password&nbsp;will&nbsp;be&nbsp;stored&nbsp;using&nbsp;the&nbsp;effective&nbsp;Password&nbsp;Encryption&nbsp;setting&nbsp;of&nbsp;the&nbsp;target&nbsp;Account.<br>
:return:&nbsp;true.</tt></dd></dl>

<dl><dt><a name="Cli-SetAccountSettings"><strong>SetAccountSettings</strong></a>(self, account_name, new_settings, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Sets&nbsp;the&nbsp;Account&nbsp;settinga.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;new_settings:&nbsp;dictionary&nbsp;is&nbsp;used&nbsp;to&nbsp;replace&nbsp;the&nbsp;Account&nbsp;settings&nbsp;dictionary.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;All&nbsp;old&nbsp;Account&nbsp;settings&nbsp;are&nbsp;removed.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:&nbsp;true.</tt></dd></dl>

<dl><dt><a name="Cli-SetAccountTelnums"><strong>SetAccountTelnums</strong></a>(self, account_name, new_telnums, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Sets&nbsp;the&nbsp;Account&nbsp;telephone&nbsp;numbers.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;new_telnums:&nbsp;list.&nbsp;All&nbsp;old&nbsp;numbers&nbsp;assigned&nbsp;to&nbsp;the&nbsp;Account&nbsp;are&nbsp;removed.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:</tt></dd></dl>

<dl><dt><a name="Cli-SetAccountType"><strong>SetAccountType</strong></a>(self, account_name, account_type, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Sets&nbsp;Account&nbsp;type.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;account_type:&nbsp;parameter&nbsp;specifies&nbsp;the&nbsp;new&nbsp;Account&nbsp;type.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(MultiMailbox&nbsp;|&nbsp;AGrade&nbsp;|&nbsp;BGrade&nbsp;|&nbsp;CGrade)<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:&nbsp;true.</tt></dd></dl>

<dl><dt><a name="Cli-UpdateAccountSettings"><strong>UpdateAccountSettings</strong></a>(self, account_name, new_settings, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Updates&nbsp;the&nbsp;Account&nbsp;settings.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;new_settings:&nbsp;dict&nbsp;is&nbsp;used&nbsp;to&nbsp;update&nbsp;the&nbsp;Account&nbsp;settings&nbsp;dictionary.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;It&nbsp;does&nbsp;not&nbsp;have&nbsp;to&nbsp;contain&nbsp;all&nbsp;settings&nbsp;data,&nbsp;the&nbsp;omitted&nbsp;settings&nbsp;will&nbsp;be&nbsp;left&nbsp;unmodified.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If&nbsp;a&nbsp;new&nbsp;setting&nbsp;value&nbsp;is&nbsp;specified&nbsp;as&nbsp;the&nbsp;string&nbsp;default,&nbsp;the&nbsp;Account&nbsp;setting&nbsp;value&nbsp;is&nbsp;removed,<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;so&nbsp;the&nbsp;default&nbsp;Account&nbsp;setting&nbsp;value&nbsp;will&nbsp;be&nbsp;used.<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:&nbsp;true.</tt></dd></dl>

<dl><dt><a name="Cli-VerifyAccountPassword"><strong>VerifyAccountPassword</strong></a>(self, account_name, password, domain_name<font color="#909090">=''</font>)</dt><dd><tt>Veryfies&nbsp;the&nbsp;Account&nbsp;password.<br>
:param&nbsp;account_name:&nbsp;specifies&nbsp;the&nbsp;name&nbsp;of&nbsp;an&nbsp;existing&nbsp;Account.<br>
:param&nbsp;password:&nbsp;string&nbsp;is&nbsp;used&nbsp;to&nbsp;specify&nbsp;the&nbsp;password&nbsp;to&nbsp;check&nbsp;(in&nbsp;the&nbsp;clear&nbsp;text&nbsp;format).<br>
:param&nbsp;domain_name:&nbsp;optional&nbsp;parameter,&nbsp;which&nbsp;specifies&nbsp;Domain&nbsp;of&nbsp;Account.<br>
:return:&nbsp;true.</tt></dd></dl>

<dl><dt><a name="Cli-__del__"><strong>__del__</strong></a>(self)</dt><dd><tt>Class&nbsp;destructor.&nbsp;Closes&nbsp;socket.</tt></dd></dl>

<dl><dt><a name="Cli-__init__"><strong>__init__</strong></a>(self, connection_parms, default_domain<font color="#909090">=''</font>, verbose<font color="#909090">=0</font>)</dt><dd><tt>Class&nbsp;initialization<br>
:param&nbsp;connection_parms:&nbsp;List&nbsp;of&nbsp;parameter&nbsp;for&nbsp;connection.<br>
&nbsp;&nbsp;&nbsp;&nbsp;Required&nbsp;parameters:<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;user<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;password<br>
&nbsp;&nbsp;&nbsp;&nbsp;Optional&nbsp;parameters(has&nbsp;deafult&nbsp;values):<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;host<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;port<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ssl_transport<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;secure_login<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;webuser_login<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;timeout<br>
:param&nbsp;default_domain:&nbsp;domain&nbsp;in&nbsp;which&nbsp;you&nbsp;prefer&nbsp;to&nbsp;find&nbsp;users,&nbsp;get&nbsp;or&nbsp;change&nbsp;domain&nbsp;parameters.<br>
:param&nbsp;verbose:&nbsp;Verbosity&nbsp;level&nbsp;of&nbsp;output.&nbsp;At&nbsp;a&nbsp;moment&nbsp;it&nbsp;has&nbsp;two&nbsp;values&nbsp;-&nbsp;0&nbsp;and&nbsp;1,<br>
&nbsp;&nbsp;&nbsp;&nbsp;and&nbsp;affects&nbsp;only&nbsp;on&nbsp;command&nbsp;response&nbsp;of&nbsp;CLI(just&nbsp;code&nbsp;ore&nbsp;code&nbsp;and&nbsp;message).</tt></dd></dl>

<hr>
Data and other attributes defined here:<br>
<dl><dt><strong>CLI_CODE</strong> = {'GEN_ERR': '501', 'INCORRECT_P_A': '515', 'OK': '200', 'OK_INLINE': '201', 'PASSWORD': '300', 'STRANGE': '10000', 'UNKNOWN_USER': '500'}</dl>

<dl><dt><strong>connection_parms</strong> = {'host': 'localhost', 'password': '', 'port': 106, 'secure_login': True, 'ssl_transport': False, 'timeout': 295, 'user': '', 'webuser_login': False}</dl>

</td></tr></table></td></tr></table>
</body></html>