## OZ Seccomp Non-Enforced Mode

(_Alpha - work in progress and still buggy.._)

It is possible to run OZ sandboxed applications with [Seccomp](https://github.com/subgraph/oz/wiki/Oz-Seccomp) filter policies in an "audit-only" mode where the policies are not enforced by killing applications that violate them. Instead, filter-matched system calls are permitted to run and the event is reported to the oz-daemon console.

This feature is intended for use during the development of seccomp blacklist/whitelist policies or performing other system-level debugging of applications sandboxed in Oz. In general users should not disable enforcement as it removes an important sandboxing control.

Running Oz applications in non-enforcement mode can be accomplished by setting the "enforce" boolean flag to false in the appropriate sub-section of the OZ policy file. For example:

    [..]
    ]
    , "seccomp": {
            "mode":"whitelist"
            , "enforce": false
            , "seccomp_whitelist":"/var/lib/oz/cells.d/evince-whitelist.seccomp"
            , "seccomp_blacklist":"/var/lib/oz/cells.d/evince-blacklist.seccomp"
	    }
    }
    [..]

When an application is configured to run without seccomp enforcement, the OZ oz-seccomp-tracer utility will monitor sandboxed processes for seccomp filter matches. oz-seccomp-tracer relies on ptrace support for seccomp to catch and record these events. 

Audit events are (for now) written to the oz-daemon output and look like this:

    [..]
    2015/08/03 22:56:10 [evince] (stderr) I ==============================================
    2015/08/03 22:56:10 [evince] (stderr) seccomp hit on sandbox pid 40 (/usr/bin/dbus-launch --autolaunch... --binary-syntax --close-stderr) syscall connect (42): 
    2015/08/03 22:56:10 [evince] (stderr) 
    2015/08/03 22:56:10 [evince] (stderr) connect(3,0x3B8C62E5270,20)
    2015/08/03 22:56:10 [evince] (stderr) I ==============================================
    2015/08/03 22:56:10 [evince] (stderr) 
    2015/08/03 22:56:10 [evince] (stderr) I ==============================================
    2015/08/03 22:56:10 [evince] (stderr) seccomp hit on sandbox pid 40 (/usr/bin/dbus-launch --autolaunch... --binary-syntax --close-stderr) syscall close (3): 
    2015/08/03 22:56:10 [evince] (stderr) 
    2015/08/03 22:56:10 [evince] (stderr) close(3)
    2015/08/03 22:56:10 [evince] (stderr) I ==============================================
    2015/08/03 22:56:10 [evince] (stderr) 
    2015/08/03 22:56:10 [evince] (stderr) I ==============================================
    2015/08/03 22:56:10 [evince] (stderr) seccomp hit on sandbox pid 40 (/usr/bin/dbus-launch --autolaunch... --binary-syntax --close-stderr) syscall write (1): 
    2015/08/03 22:56:10 [evince] (stderr) 
    2015/08/03 22:56:10 [evince] (stderr) write(2,"Autolaunch error: X11 initialization failed.\n",45)
    2015/08/03 22:56:10 [evince] (stderr) I ==============================================
    2015/08/03 22:56:10 [evince] (stderr) 
    2015/08/03 22:56:10 [evince] (stderr) I ==============================================
    2015/08/03 22:56:10 [evince] (stderr) seccomp hit on sandbox pid 40 (/usr/bin/dbus-launch --autolaunch... --binary-syntax --close-stderr) syscall exit_group (231): 
    2015/08/03 22:56:10 [evince] (stderr) 
    2015/08/03 22:56:10 [evince] (stderr) exit_group(1)
    2015/08/03 22:56:10 [evince] (stderr) I ==============================================
    2015/08/03 22:56:10 [evince] (stderr) 
    2015/08/03 22:56:10 [evince] (stderr) I ==============================================
    2015/08/03 22:56:10 [evince] (stderr) seccomp hit on sandbox pid 38 (/usr/bin/evince.unsafe) syscall wait4 (61): 
    [..]
    2015/08/04 01:58:08 [evince] (stderr) I ==============================================
    2015/08/04 01:58:08 [evince] (stderr) seccomp hit on sandbox pid 39 (/usr/bin/evince.unsafe) syscall stat (4): 
    2015/08/04 01:58:08 [evince] (stderr) 
    2015/08/04 01:58:08 [evince] (stderr) stat("/usr/share/fonts/X11/100dpi/helvB18.pcf.gz",0x3F897CD52B0)
    2015/08/04 01:58:08 [evince] (stderr) I ==============================================
    2015/08/04 01:58:08 [evince] (stderr) 
    [..]

In the future we will develop tools to further aid debugging and policy development.