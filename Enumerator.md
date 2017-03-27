[Home](Home) ▸ **Enumerator**

#### Server rule flags
    enum E_SERVER_RULE_FLAGS (<<= 1)
    {
	    CON_VARFLAG_DEBUG = 1,
	    CON_VARFLAG_READONLY,
	    CON_VARFLAG_RULE,
	    CON_VARFLAG_UNREMOVABLE
    };

#### SCM event types
    enum E_SCM_EVENT_TYPE
    {
        SCM_EVENT_PAINTJOB = 1,
        SCM_EVENT_MOD = 2,
        SCM_EVENT_RESPRAY = 3,
        SCM_EVENT_MOD_SHOP = 4
    };

#### BitStream data types
    enum
    {
	    BS_BOOL,
	    BS_CHAR,
	    BS_UNSIGNEDCHAR,
	    BS_SHORT,
	    BS_UNSIGNEDSHORT,
	    BS_INT,
	    BS_UNSIGNEDINT,
	    BS_FLOAT,
	    BS_STRING
    };