```
2015-08-26T12:00:23+00:00
Scanning /home/xedemo/xe-core
Including file extensions: php
Processed 143695 lines contained in 605 files.
Processing took 16.376048088074 seconds.
```

# nuance
#### /home/xedemo/xe-core/classes/context/Context.class.php
* funcGetArg
 * Line 1685: `		$args_list = func_get_args();`

#### /home/xedemo/xe-core/classes/object/Object.class.php
* funcGetArg
 * Line 156: `		$args = func_get_args();`

#### /home/xedemo/xe-core/classes/security/Security.class.php
* funcGetArg
 * Line 35: `		$varNames = func_get_args();`

#### /home/xedemo/xe-core/classes/security/htmlpurifier/library/HTMLPurifier/ErrorCollector.php
* funcGetArg
 * Line 39: `            $args = func_get_args();`

#### /home/xedemo/xe-core/classes/security/htmlpurifier/library/HTMLPurifier/Filter/ExtractStyleBlocks.php
* foreachByReference
 * Line 54: `            foreach ($style_blocks as &$style) {`

#### /home/xedemo/xe-core/classes/security/htmlpurifier/library/HTMLPurifier/HTMLModule.php
* funcGetArg
 * Line 203: `        if (is_string($list)) $list = func_get_args();`

#### /home/xedemo/xe-core/config/func.inc.php
* funcGetArg
 * Line 276: `	$args_list = func_get_args();`
 * Line 292: `	$args_list = func_get_args();`
 * Line 312: `	$args_list = func_get_args();`
 * Line 331: `	$args_list = func_get_args();`
 * Line 353: `	$args_list = func_get_args();`
 * Line 377: `	$args_list = func_get_args();`
 * Line 395: `	$args_list = func_get_args();`
 * Line 412: `	$args_list = func_get_args();`

#### /home/xedemo/xe-core/libs/FirePHPCore/FirePHP.class.php
* funcGetArg
 * Line 620: `      switch(func_get_arg(1)) {`
 * Line 631: `          $Type = func_get_arg(1);`
 * Line 634: `          $Label = func_get_arg(1);`
 * Line 639: `      $Type = func_get_arg(2);`
 * Line 640: `      $Label = func_get_arg(1);`
 * Line 643: `      $Type = func_get_arg(2);`
 * Line 644: `      $Label = func_get_arg(1);`
 * Line 645: `      $Options = func_get_arg(3);`

#### /home/xedemo/xe-core/libs/FirePHPCore/fb.php
* funcGetArg
 * Line 58: `  $args = func_get_args();`
 * Line 133: `    $args = func_get_args();`

#### /home/xedemo/xe-core/libs/PEAR/HTTP/Request.php
* arrayValueByReference
 * Line 680: `            $sockets[$sockKey] =& $this->_sock;`

#### /home/xedemo/xe-core/libs/PEAR.1.9/HTTP/Request2/Adapter/Socket.php
* arrayValueByReference
 * Line 262: `            self::$sockets[$socketKey] =& $this->socket;`
 * Line 284: `            self::$sockets[$socketKey] =& $this->socket;`
 * Line 474: `            self::$challenges[$prefix] =& $challenge;`

#### /home/xedemo/xe-core/libs/PEAR.1.9.5/HTTP/Request2/Adapter/Socket.php
* arrayValueByReference
 * Line 291: `            self::$sockets[$socketKey] =& $this->socket;`
 * Line 478: `            self::$challenges[$prefix] =& $challenge;`

#### /home/xedemo/xe-core/libs/PEAR.1.9.5/Net/URL2.php
* foreachByReference
 * Line 718: `        foreach ($fields as &$field) {`

#### /home/xedemo/xe-core/tests/Install/InstallTester.php
* funcGetArg
 * Line 46: `        return $this->scenario->runStep(new \Codeception\Step\Action('haveInDatabase', func_get_args()));`
 * Line 75: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeInDatabase', func_get_args()));`
 * Line 102: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeInDatabase', func_get_args()));`
 * Line 133: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeInDatabase', func_get_args()));`
 * Line 162: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeInDatabase', func_get_args()));`
 * Line 189: `        return $this->scenario->runStep(new \Codeception\Step\Action('grabFromDatabase', func_get_args()));`
 * Line 212: `        return $this->scenario->runStep(new \Codeception\Step\Action('setHeader', func_get_args()));`
 * Line 236: `        return $this->scenario->runStep(new \Codeception\Step\Action('deleteHeader', func_get_args()));`
 * Line 249: `        return $this->scenario->runStep(new \Codeception\Step\Condition('amHttpAuthenticated', func_get_args()));`
 * Line 270: `        return $this->scenario->runStep(new \Codeception\Step\Condition('amOnPage', func_get_args()));`
 * Line 287: `        return $this->scenario->runStep(new \Codeception\Step\Condition('amOnUrl', func_get_args()));`
 * Line 314: `        return $this->scenario->runStep(new \Codeception\Step\Condition('amOnSubdomain', func_get_args()));`
 * Line 340: `        return $this->scenario->runStep(new \Codeception\Step\Action('executeInGuzzle', func_get_args()));`
 * Line 378: `        return $this->scenario->runStep(new \Codeception\Step\Action('click', func_get_args()));`
 * Line 401: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('see', func_get_args()));`
 * Line 422: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('see', func_get_args()));`
 * Line 445: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSee', func_get_args()));`
 * Line 466: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSee', func_get_args()));`
 * Line 488: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeLink', func_get_args()));`
 * Line 508: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeLink', func_get_args()));`
 * Line 530: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeLink', func_get_args()));`
 * Line 550: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeLink', func_get_args()));`
 * Line 572: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeInCurrentUrl', func_get_args()));`
 * Line 592: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeInCurrentUrl', func_get_args()));`
 * Line 611: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeInCurrentUrl', func_get_args()));`
 * Line 628: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeInCurrentUrl', func_get_args()));`
 * Line 649: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeCurrentUrlEquals', func_get_args()));`
 * Line 668: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeCurrentUrlEquals', func_get_args()));`
 * Line 689: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeCurrentUrlEquals', func_get_args()));`
 * Line 708: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeCurrentUrlEquals', func_get_args()));`
 * Line 728: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeCurrentUrlMatches', func_get_args()));`
 * Line 746: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeCurrentUrlMatches', func_get_args()));`
 * Line 766: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeCurrentUrlMatches', func_get_args()));`
 * Line 784: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeCurrentUrlMatches', func_get_args()));`
 * Line 807: `        return $this->scenario->runStep(new \Codeception\Step\Action('grabFromCurrentUrl', func_get_args()));`
 * Line 828: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeCheckboxIsChecked', func_get_args()));`
 * Line 847: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeCheckboxIsChecked', func_get_args()));`
 * Line 867: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeCheckboxIsChecked', func_get_args()));`
 * Line 885: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeCheckboxIsChecked', func_get_args()));`
 * Line 911: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeInField', func_get_args()));`
 * Line 935: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeInField', func_get_args()));`
 * Line 961: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeInField', func_get_args()));`
 * Line 985: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeInField', func_get_args()));`
 * Line 1054: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeInFormFields', func_get_args()));`
 * Line 1121: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeInFormFields', func_get_args()));`
 * Line 1170: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeInFormFields', func_get_args()));`
 * Line 1217: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeInFormFields', func_get_args()));`
 * Line 1325: `        return $this->scenario->runStep(new \Codeception\Step\Action('submitForm', func_get_args()));`
 * Line 1345: `        return $this->scenario->runStep(new \Codeception\Step\Action('fillField', func_get_args()));`
 * Line 1374: `        return $this->scenario->runStep(new \Codeception\Step\Action('selectOption', func_get_args()));`
 * Line 1392: `        return $this->scenario->runStep(new \Codeception\Step\Action('checkOption', func_get_args()));`
 * Line 1410: `        return $this->scenario->runStep(new \Codeception\Step\Action('uncheckOption', func_get_args()));`
 * Line 1430: `        return $this->scenario->runStep(new \Codeception\Step\Action('attachFile', func_get_args()));`
 * Line 1446: `        return $this->scenario->runStep(new \Codeception\Step\Action('sendAjaxGetRequest', func_get_args()));`
 * Line 1473: `        return $this->scenario->runStep(new \Codeception\Step\Action('sendAjaxPostRequest', func_get_args()));`
 * Line 1498: `        return $this->scenario->runStep(new \Codeception\Step\Action('sendAjaxRequest', func_get_args()));`
 * Line 1521: `        return $this->scenario->runStep(new \Codeception\Step\Action('grabTextFrom', func_get_args()));`
 * Line 1544: `        return $this->scenario->runStep(new \Codeception\Step\Action('grabAttributeFrom', func_get_args()));`
 * Line 1556: `        return $this->scenario->runStep(new \Codeception\Step\Action('grabValueFrom', func_get_args()));`
 * Line 1581: `        return $this->scenario->runStep(new \Codeception\Step\Action('setCookie', func_get_args()));`
 * Line 1597: `        return $this->scenario->runStep(new \Codeception\Step\Action('grabCookie', func_get_args()));`
 * Line 1619: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeCookie', func_get_args()));`
 * Line 1639: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeCookie', func_get_args()));`
 * Line 1656: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeCookie', func_get_args()));`
 * Line 1671: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeCookie', func_get_args()));`
 * Line 1687: `        return $this->scenario->runStep(new \Codeception\Step\Action('resetCookie', func_get_args()));`
 * Line 1715: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeElement', func_get_args()));`
 * Line 1741: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeElement', func_get_args()));`
 * Line 1765: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeElement', func_get_args()));`
 * Line 1787: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeElement', func_get_args()));`
 * Line 1809: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeNumberOfElements', func_get_args()));`
 * Line 1829: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeNumberOfElements', func_get_args()));`
 * Line 1851: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeOptionIsSelected', func_get_args()));`
 * Line 1871: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeOptionIsSelected', func_get_args()));`
 * Line 1893: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeOptionIsSelected', func_get_args()));`
 * Line 1913: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeOptionIsSelected', func_get_args()));`
 * Line 1924: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seePageNotFound', func_get_args()));`
 * Line 1933: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seePageNotFound', func_get_args()));`
 * Line 1948: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeResponseCodeIs', func_get_args()));`
 * Line 1961: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeResponseCodeIs', func_get_args()));`
 * Line 1982: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeInTitle', func_get_args()));`
 * Line 2001: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeInTitle', func_get_args()));`
 * Line 2016: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeInTitle', func_get_args()));`
 * Line 2029: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeInTitle', func_get_args()));`
 * Line 2039: `        return $this->scenario->runStep(new \Codeception\Step\Action('cleanup', func_get_args()));`
 * Line 2052: `        return $this->scenario->runStep(new \Codeception\Step\Condition('amInPath', func_get_args()));`
 * Line 2073: `        return $this->scenario->runStep(new \Codeception\Step\Action('openFile', func_get_args()));`
 * Line 2091: `        return $this->scenario->runStep(new \Codeception\Step\Action('deleteFile', func_get_args()));`
 * Line 2109: `        return $this->scenario->runStep(new \Codeception\Step\Action('deleteDir', func_get_args()));`
 * Line 2128: `        return $this->scenario->runStep(new \Codeception\Step\Action('copyDir', func_get_args()));`
 * Line 2150: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeInThisFile', func_get_args()));`
 * Line 2170: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeInThisFile', func_get_args()));`
 * Line 2193: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeFileContentsEqual', func_get_args()));`
 * Line 2214: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeFileContentsEqual', func_get_args()));`
 * Line 2234: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeInThisFile', func_get_args()));`
 * Line 2252: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeInThisFile', func_get_args()));`
 * Line 2262: `        return $this->scenario->runStep(new \Codeception\Step\Action('deleteThisFile', func_get_args()));`
 * Line 2283: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('seeFileFound', func_get_args()));`
 * Line 2302: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('seeFileFound', func_get_args()));`
 * Line 2316: `        return $this->scenario->runStep(new \Codeception\Step\ConditionalAssertion('dontSeeFileFound', func_get_args()));`
 * Line 2328: `        return $this->scenario->runStep(new \Codeception\Step\Assertion('dontSeeFileFound', func_get_args()));`
 * Line 2346: `        return $this->scenario->runStep(new \Codeception\Step\Action('cleanDir', func_get_args()));`
 * Line 2359: `        return $this->scenario->runStep(new \Codeception\Step\Action('writeToFile', func_get_args()));`

#### /home/xedemo/xe-core/tests/_bootstrap.php
* funcGetArg
 * Line 7: `	$args = func_get_args();`

#### /home/xedemo/xe-core/tests/unit/UnitTester.php
* funcGetArg
 * Line 38: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertEquals', func_get_args()));`
 * Line 52: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertNotEquals', func_get_args()));`
 * Line 68: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertSame', func_get_args()));`
 * Line 82: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertNotSame', func_get_args()));`
 * Line 96: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertGreaterThan', func_get_args()));`
 * Line 106: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertGreaterThen', func_get_args()));`
 * Line 120: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertGreaterThanOrEqual', func_get_args()));`
 * Line 130: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertGreaterThenOrEqual', func_get_args()));`
 * Line 144: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertLessThan', func_get_args()));`
 * Line 158: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertLessThanOrEqual', func_get_args()));`
 * Line 172: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertContains', func_get_args()));`
 * Line 186: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertNotContains', func_get_args()));`
 * Line 199: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertEmpty', func_get_args()));`
 * Line 212: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertNotEmpty', func_get_args()));`
 * Line 225: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertNull', func_get_args()));`
 * Line 238: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertNotNull', func_get_args()));`
 * Line 251: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertTrue', func_get_args()));`
 * Line 264: `        return $this->scenario->runStep(new \Codeception\Step\Action('assertFalse', func_get_args()));`
 * Line 276: `        return $this->scenario->runStep(new \Codeception\Step\Action('fail', func_get_args()));`

#### /home/xedemo/xe-core/tools/minify/jsminplus/jsminplus.php
* funcGetArg
 * Line 1304: `			$args = func_get_args();;`


# critical
#### /home/xedemo/xe-core/classes/db/DBMysql.class.php
* deprecatedFunctions
 * Line 69: `		$result = @mysql_connect($connection["db_hostname"], $connection["db_userid"], $connection["db_password"]);`
 * Line 74: `		if(mysql_error())`
 * Line 76: `			$this->setError(mysql_errno(), mysql_error());`
 * Line 80: `		if(version_compare(mysql_get_server_info($result), '4.1', '<'))`
 * Line 82: `			$this->setError(-1, 'XE cannot be installed under the version of mysql 4.1. Current mysql version is ' . mysql_get_server_info());`
 * Line 86: `		@mysql_select_db($connection["db_database"], $result);`
 * Line 87: `		if(mysql_error())`
 * Line 89: `			$this->setError(mysql_errno(), mysql_error());`
 * Line 113: `		@mysql_close($connection);`
 * Line 128: `			$string = @mysql_real_escape_string($string);`
 * Line 173: `		$result = mysql_query($query, $connection);`
 * Line 175: `		if(mysql_error($connection))`
 * Line 177: `			$this->setError(mysql_errno($connection), mysql_error($connection));`
 * Line 613: `		return mysql_insert_id($connection);`
 * Line 622: `		return mysql_fetch_object($result);`
 * Line 631: `		return mysql_free_result($result);`

#### /home/xedemo/xe-core/classes/db/DBMysql_innodb.class.php
* deprecatedFunctions
 * Line 41: `		@mysql_close($connection);`
 * Line 105: `		$result = @mysql_query($query, $connection);`
 * Line 107: `		if(mysql_error($connection))`
 * Line 109: `			$this->setError(mysql_errno($connection), mysql_error($connection));`

#### /home/xedemo/xe-core/classes/object/Object.class.php
* reservedNames
 * Line 8: `class Object`

#### /home/xedemo/xe-core/classes/security/htmlpurifier/library/HTMLPurifier/HTMLModule/Tidy.php
* variableInterpolation
 * Line 126: `                    // $e->$type[$attr], so I have to assign a ref.`

#### /home/xedemo/xe-core/libs/PEAR.1.9/HTTP/Request2.php
* deprecatedFunctions
 * Line 747: `        if ($magicQuotes = get_magic_quotes_runtime()) {`
 * Line 748: `            set_magic_quotes_runtime(false);`
 * Line 762: `            set_magic_quotes_runtime(true);`

#### /home/xedemo/xe-core/libs/PEAR.1.9.5/HTTP/Request2.php
* deprecatedFunctions
 * Line 863: `        if ($magicQuotes = get_magic_quotes_runtime()) {`
 * Line 864: `            set_magic_quotes_runtime(false);`
 * Line 878: `            set_magic_quotes_runtime(true);`

#### /home/xedemo/xe-core/libs/phpmailer/class.phpmailer.php
* deprecatedFunctions
 * Line 1077: `    $magic_quotes = get_magic_quotes_runtime();`
 * Line 1078: `    set_magic_quotes_runtime(0);`
 * Line 1082: `    set_magic_quotes_runtime($magic_quotes);`

#### /home/xedemo/xe-core/libs/phpmailer/phpmailer.php
* deprecatedFunctions
 * Line 1324: `      $magic_quotes = get_magic_quotes_runtime();`
 * Line 1325: `      set_magic_quotes_runtime(0);`
 * Line 1329: `    if (PHP_VERSION < 5) { set_magic_quotes_runtime($magic_quotes); }`

#### /home/xedemo/xe-core/tools/dbxml_validator/connect_wrapper.php
* deprecatedFunctions
 * Line 321: `			$string = @mysql_real_escape_string($string);`


# syntax
#### /home/xedemo/xe-core/libs/PEAR/HTTP/Request.php
* syntax
 * Line 388: `        $this->_proxy_user = $user; //Parse error: syntax error, unexpected 'new' (T_NEW) on line 388`

#### /home/xedemo/xe-core/libs/PEAR/PEAR.php
* syntax
 * Line 569: `                break; //Parse error: syntax error, unexpected 'new' (T_NEW) on line 569`