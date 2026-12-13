# Code Health

## 2026-12-13 - Look for Trouble

<!-- generated-by: llm-quality-scan -->

- repo: `lancer1977/itgmania`
- path: `lancer1977/itgmania`
- branch: `dev`
- trigger: scheduled
- reviewed_at_utc: 2026-12-13T09:08:03Z
- reviewed_from: `6bea4d25be4e2825e5d4079b7fe6f405dfeb8d55`
- validation_commands:
  - `ruff check --select E9,F63,F7,F811,F821,F823,B,ASYNC,S110,S112,S324,S602,S605`
  - `eslint --no-config-lookup --format json`
  - `shellcheck -f json1 -S warning`
  - `cs-static-patterns`
- next_review_at: 2026-12-27T00:00:00Z

### code issues

- active:
  - LQS-3e2be0e2 | medium | Unused variable | `extern/pcre/ltmain.sh:392` (`EXIT_SKIP`) | EXIT_SKIP appears unused. Verify use (or export if used externally).
  - LQS-a31a496a | medium | Unassigned variable referenced | `extern/pcre/ltmain.sh:622` (`_G_current_value`) | eval _G_current_value='`$ECHO $'$1'`'
  - LQS-db697e3a | medium | max_cmd_len is referenced but not assigned. | `extern/pcre/ltmain.sh:840` (`max_cmd_len`) | func_len_result=`expr "$1" : ".*" 2>/dev/null // echo $max_cmd_len`
  - LQS-3d4417e4 | medium | RANDOM is undefined in POSIX sh | `extern/pcre/ltmain.sh:914` (`RANDOM`) | RANDOM-0$$
  - LQS-c50cdb3c | medium | func_dirname_result is referenced but not assigned | `extern/pcre/ltmain.sh:1008` (`func_dirname_result`) | func_dirname "$func_normal_abspath_result"
  - LQS-f77e5e83 | medium | Use 'var=value' to assign variables | `extern/pcre/ltmain.sh:1137` (`set`) | set start "" ""
  - LQS-33f07686 | medium | Quote this to prevent word splitting | `extern/pcre/ltmain.sh:1182` (`if test xyes = `(x=; printf -v x %q yes; echo x"`) | `$ECHO "$2" / $SED
  - LQS-eec42a99 | medium | In POSIX sh, printf -v is undefined | `extern/pcre/ltmain.sh:1182` (`if test xyes = `(x=; printf -v x %q yes; echo x"`) | printf -v _GL_test_printf_tilde %q '~'
  - LQS-5dba9394 | medium | In POSIX sh, printf -v is undefined | `extern/pcre/ltmain.sh:1187` (`printf -v func_quotefast_eval_result %q "$1"`) | printf -v func_quotefast_eval_result %q "$1"
  - LQS-103ea4c6 | medium | Quote this to prevent word splitting | `extern/pcre/ltmain.sh:1481` (`test "x$1" = x`func_sort_ver "$1" "$2" | $SED 1q`) | eval "$_G_user_locale $_G_cmd"
  - LQS-3bff7e73 | medium | hookable_fns is referenced but not assigned. | `extern/pcre/ltmain.sh:1620` (`hookable_fns`) | hookable_fns is referenced but not assigned.
  - LQS-593daba1 | medium | Use 'var=value' for variable assignment | `extern/pcre/ltmain.sh:1877` (`set dummy --warnings none ${1+"$@"}`) | set dummy --warnings none ${1+"$@"}
  - LQS-d1af7c43 | medium | Use 'var=value' for variable assignment | `extern/pcre/ltmain.sh:1917` (`set dummy "$func_split_equals_lhs" \`) | set dummy "$func_split_equals_lhs" "$func_split_equals_rhs" ${1+"$@"}
  - LQS-4fdd38e9 | medium | Use 'var=value' for variable assignment | `extern/pcre/ltmain.sh:1925` (`set dummy "$func_split_short_opt_name" \`) | set dummy "$func_split_short_opt_name" "$func_split_short_opt_arg" ${1+"$@"}
  - LQS-d32e3fa1 | medium | Use 'var=value' for variable assignment | `extern/pcre/ltmain.sh:1931` (`-\?*|-h*|-v*|-x*)`) | set dummy "-$func_split_short_opt_arg" ${1+"$@"}
  - LQS-d7e98e74 | medium | Use var=$(command) to assign output (or quote to assign string) | `extern/pcre/ltmain.sh:2025` (`exit_cmd=exit`) | eval 'x=a/b/c; test 5aa/bb/cc = "${#x}${x%%/*}${x%/*}${x#*/}${x##*/}"'
  - LQS-1f29c6f6 | high | Useless assignment | `Utils/Font generation/Text.js:223` (`TextLayer`) | TextLayer = MakeBorder(TextLayer, doc.artLayers, Font.Border);
  - LQS-242af873 | high | Redeclaration of variable | `Utils/Font generation/Text.js:261` (`c`) | for(var c = str.length-1; c >= 0; --c)
  - LQS-a921cd62 | high | Useless assignment | `Utils/Font generation/Text.js:108` (`file`) | var file = new File(TemplatePath); file = null;
- false_positives: none
- stale:
  - none
- reopened:
  - none
- status: active

### next

- recommended_next_slice: Fix `LQS-3e2be0e2` (Unused variable) in `extern/pcre/ltmain.sh:392`
- owner: repository-owner
- follow_up_owner: repository-owner
- next_revisit_date: 2026-12-27
- next_work_picker_offered: housekeeping
- next_work_picker_choice: pending
