Siehe auch [Issue #29](https://github.com/Kebap/krrrcks-mudlet/issues/29)

## TriggerPackage

Noch nicht weiter betrachtet. Benötigt vermutlich einige Umstellungen im Code. Derzeit kann nur Trigger mit 1 Regex oder 1 Substring Pattern erstellt werden. Wir haben viele Trigger mit mehreren Patterns.

## ScriptPackage

Noch nicht weiter betrachtet. Derzeit existiert kein Befehl, um Scripts Objekte anzulegen. Müssten in andere Objekte verschoben werden. Da manche Scripts derzeit durch Events aktiviert werden, müsste auch das woanders stattfinden.

# AliasPackage

## 1 AliasGroup - Krrrcks: Kleinkram
### XML
        <AliasGroup isActive="yes" isFolder="yes">
            <name>Krrrcks: Kleinkram</name>
            <script>--[[ Hier sammel ich Kleinkram, der nirgendwo anders gut hinpasst. Kleinere Skripte
    und Aliase ]]--</script>
            <command></command>
            <packageName></packageName>
            <regex></regex>
### LUA
    item_type = "alias"
    item_name = "Krrrcks:  Kleinkram"
    
    if exists(item_name, item_type) == 0 then
        permGroup(item_name, item_type)
    end

## 2 Alias - Umlaute
### XML
     <Alias isActive="yes" isFolder="no">
                <name>Umlaute</name>
                <script>-- echo(&quot;&lt;UMLAUTE herausgenommen&gt; &lt;&quot;..command..&quot;&gt;\n&quot;);
    command = string.gsub(command, 'ü', 'ue' );
    command = string.gsub(command, 'ö', 'oe' );
    command = string.gsub(command, 'ä', 'ae' );
    command = string.gsub(command, 'Ä', 'Ae' );
    command = string.gsub(command, 'Ö', 'Oe' );
    command = string.gsub(command, 'Ü', 'Ue' );
    command = string.gsub(command, 'ß', 'ss' );
    
    send(command);</script>
                <command></command>
                <packageName></packageName>
                <regex>ü|ö|ä|Ü|Ö|Ä|ß</regex>
            </Alias>
### LUA
    code_type = "alias"
    code_name = "Umlaute"
    code_group = "Krrrcks: Kleinkram"
    code_regex = "ü|ö|ä|Ü|Ö|Ä|ß"
    code_string = [[-- 
    -- echo("<UMLAUTE herausgenommen> < "..command.. ">\n");
    command = string.gsub(command, 'ü', 'ue' );
    command = string.gsub(command, 'ö', 'oe' );
    command = string.gsub(command, 'ä', 'ae' );
    command = string.gsub(command, 'Ä', 'Ae' );
    command = string.gsub(command, 'Ö', 'Oe' );
    command = string.gsub(command, 'Ü', 'Ue' );
    command = string.gsub(command, 'ß', 'ss' );
    
    send(command);
    ]]
    
    if exists(code_name, code_type) == 0 then
        permAlias(code_name, code_group, code_regex, code_string)
    end


## 3 Alias - Haus betreten
### XML
<Alias isActive="yes" isFolder="no">
                <name>Haus betreten</name>
                <script>-- Mit &quot;#haus&lt;name&gt;&quot; ein Seherhaus aufschliessen und betreten; 
    -- wird der Name weggelassen, wird automatisch ME.name angehaengt.
    
    local wessen = matches[2] 
    
    if wessen == &quot;&quot; then wessen = ME.name end
    
    if wessen then
        send(&quot;schliesse haus von &quot; .. wessen .. &quot; auf&quot;)
        send(&quot;oeffne haus von &quot; .. wessen)
        send(&quot;betrete haus von &quot; .. wessen)
        send(&quot;schliesse haus&quot;)
        send(&quot;schliesse haus ab&quot;)
    end</script>
                <command></command>
                <packageName></packageName>
                <regex>^#haus(.*)$</regex>
            </Alias>

### LUA
    code_type = "alias"
    code_name = "Haus betreten"
    code_group = "Krrrcks: Kleinkram"
    code_regex = "^#haus(.*)$"
    code_string = [[-- 
    -- Mit "#haus<name>" ein Seherhaus aufschliessen und betreten; 
    -- wird der Name weggelassen, wird automatisch ME.name angehaengt.
    --
    
    local wessen = matches[2] 
    
    if wessen == "" then wessen = ME.name end
    
    if wessen then
        send("schliesse haus von " .. wessen .. " auf")
        send("oeffne haus von " .. wessen)
        send("betrete haus von " .. wessen)
        send("schliesse haus")
        send("schliesse haus ab")
    end
    ]]
    
    if exists(code_name, code_type) == 0 then
        permAlias(code_name, code_group, code_regex, code_string)
    end


## 4 Alias - Umlaute
## XML

## LUA


2 Alias - Umlaute
## XML

## LUA


2 Alias - Umlaute
## XML

## LUA


2 Alias - Umlaute
## XML

## LUA


2 Alias - Umlaute
## XML

## LUA


2 Alias - Umlaute
## XML

## LUA


2 Alias - Umlaute
## XML

## LUA


2 Alias - Umlaute
## XML

## LUA


2 Alias - Umlaute
## XML

## LUA


2 Alias - Umlaute
## XML

## LUA


2 Alias - Umlaute
## XML

## LUA



# KeyPackage

