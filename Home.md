**Execute via the command line:**   
`MSCRMDataSync.exe config.xml`

**Config is simple!**  
* Source  
 * Type sould be set to either "server" or "file"  
 * Connection string as documented here http://msdn.microsoft.com/en-gb/library/gg695810.aspx  
* Destination  
 * Type sould be set to either "server" or "file"  
 * Connection string as documented here http://msdn.microsoft.com/en-gb/library/gg695810.aspx  
* Query - A fetchxml query of the records to export from the source (Source Type="server" ONLY)  
* Batchsize - Set the batch size. Number of records submitted to the server per request (Source Type="server" ONLY)
Type - Set this to "Many2Many" to sync N:N relationships (Fetch entity should be the relationship entity e.g. "contactorders")  

**Sample Config**  

    <mscrmdatasync>
        <source type="file">output.data</source>
        <destination type="server">Url=http://localhost/Vanilla; Domain=myDomain; Username=Administrator; Password=Password1;</destination>
        <query>
            <![CDATA[
                <fetch version="1.0" output-format="xml-platform" mapping="logical" distinct="false">
                    <entity name="contact">
                        <attribute name="fullname" />
                        <attribute name="parentcustomerid" />
                        <attribute name="telephone1" />
                        <attribute name="emailaddress1" />
                        <attribute name="contactid" />
                        <attribute name="lastname" />
                        <attribute name="firstname" />
                        <order attribute="fullname" descending="false" />
                        <filter type="and">
                            <condition attribute="ownerid" operator="eq-userid" />
                            <condition attribute="statecode" operator="eq" value="0" />
                        </filter>
                    </entity>
                </fetch>
            ]]>
        </query>
        <batchsize>10</batchsize>
        <type></type>
    </mscrmdatasync>