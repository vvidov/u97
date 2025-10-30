[📋 Table of Contents](../toc.md)

---

# Comments 

Uniface recognizes the first semicolon (;) on a line that occurs outside a string constant, as the start of a comment. All the remaining characters, with the exception of a continuation marker (%\), on the line are treated as comment. 

The following Proc examples shows comment between lines of Proc code:

    entry myProc
    ; This Proc entry logs $procerror
    if ($procerror < 0)
      putmess "Error - $procerror = %%$procerror"
    endif
    done

The following Proc examples shows comment after a Proc instruction:

    entry myProc
    if ($procerror < 0) ; if an error occurred
      putmess "Error - $procerror = %%$procerror"
    endif
    done