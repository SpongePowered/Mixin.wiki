### Quick Navigation

<table width="100%">
    <tr><th>Short Name</th><th>Full Name</th></tr>
    <tr><td><a href="#head">HEAD</a></td><td>org.spongepowered.asm.mixin.injection.points.MethodHead</td></tr>
    <tr><td><a href="#return">RETURN</a></td><td>org.spongepowered.asm.mixin.injection.points.BeforeReturn</td></tr>
    <tr><td><a href="#tail">TAIL</a></td><td>org.spongepowered.asm.mixin.injection.points.BeforeFinalReturn</td></tr>
    <tr><td><a href="#invoke">INVOKE</a></td><td>org.spongepowered.asm.mixin.injection.points.BeforeInvoke</td></tr>
    <tr><td><a href="#invokestring">INVOKE_STRING</a></td><td>org.spongepowered.asm.mixin.injection.points.BeforeStringInvoke</td></tr>
    <tr><td><a href="#invokeassign">INVOKE_ASSIGN</a></td><td>org.spongepowered.asm.mixin.injection.points.AfterInvoke</td></tr>
    <tr><td><a href="#field">FIELD</a></td><td>org.spongepowered.asm.mixin.injection.points.BeforeFieldAccess</td></tr>
    <tr><td><a href="#new">NEW</a></td><td>org.spongepowered.asm.mixin.injection.points.BeforeNew</td></tr>
    <tr><td><a href="#constant">CONSTANT</a></td><td>org.spongepowered.asm.mixin.injection.points.BeforeConstant</td></tr>
</table>

<a name="head"></a>
## MethodHead
> ### Overview
> <table> 
> <tr><td nowrap><b>Short name</b></td><td><tt>HEAD</tt></td></tr>
> <tr><td><b>Full name</b></td><td><tt>org.spongepowered.asm.mixin.injection.points.MethodHead</tt></td></tr>
> <tr><td><b>Options</b></td><td><i>None</i></td></tr>
> <tr><td><b>Arguments</b></td><td><i>None</i></td></tr>
> </table>
> 
> ### Description
> This injection point always returns the first instruction in the candidate list. When selecting within a method, this is always the first instruction in the method. When selecting in a slice, this is always the first instruction in the slice.
> ### Notes
> This injection point is guaranteed to select only 1 instruction.

---
<a name="return"></a>
## BeforeReturn
> ### Overview
> <table> 
> <tr><td nowrap><b>Short name</b></td><td><tt>RETURN</tt></td></tr>
> <tr><td><b>Full name</b></td><td><tt>org.spongepowered.asm.mixin.injection.points.BeforeReturn</tt></td></tr>
> <tr><td><b>Options</b></td><td>
> <dl><dt>ordinal</dt><dd>the ordinal of the <tt>RETURN</tt> instruction to select (indexed from <tt>0</tt>)</dd></dl>
> </td></tr>
> <tr><td><b>Arguments</b></td><td><i>None</i></td></tr>
> </table>
> 
> ### Description
> This injection point selects <tt>RETURN</tt> opcodes in the target instruction list. If <tt>ordinal</tt> is not specified, all <tt>RETURN</tt> instructions are selected.
>
> <table><thead><tr><th>ordinal</th><th>search in</th><th>result</th><th>reason</th></tr></thead>
> <tbody>
> <tr><td>Omitted</td><td>Method</td><td>1 or more instructions</td><td>method is guaranteed to always have at least 1 <tt>RETURN</tt></tr>
> <tr><td>Specified</td><td>Method</td><td>0 or 1 instructions</td><td><tt>RETURN</tt> with matching <tt>ordinal</tt> may not be present</td></tr>
> <tr><td>Omitted</td><td>Slice</td><td>0 or more instructions</td><td>Matches all <tt>RETURN</tt>s in slice, slice may not contain any</td></tr>
> <tr><td>Specified</td><td>Slice</td><td>0 or 1 instructions</td><td>Matches one <tt>RETURN</tt>s in slice, slice may not contain a matching insn</td></tr>
> </tbody></table>
> ### Notes
> This is the only injection point which is allowed to be used when an <tt>&#64;Inject</tt> injector targets a constructor.
> 
> When used in combination with [cancellable non-void injections](https://github.com/SpongePowered/Mixin/wiki/Advanced-Mixin-Usage---Callback-Injectors#5-targets-with-non-void-return-types) this injection point will make the return type available within the <tt>CallbackInfoReturnable</tt> via the <tt>getReturnType()</tt> method.

---
<a name="tail"></a>
## BeforeFinalReturn
> ### Overview
> <table> 
> <tr><td nowrap><b>Short name</b></td><td><tt>TAIL</tt></td></tr>
> <tr><td><b>Full name</b></td><td><tt>org.spongepowered.asm.mixin.injection.points.BeforeFinalReturn</tt></td></tr>
> <tr><td><b>Options</b></td><td><i>None</i></td></tr>
> <tr><td><b>Arguments</b></td><td><i>None</i></td></tr>
> </table>
> 
> ### Description
> This injection point returns the final `RETURN` opcode in the target method.
> ### Notes
> Note that the last `RETURN` opcode may not correspond to the notional "bottom" of a method in the original Java source, since conditional expressions can cause the bytecode emitted to differ significantly in order from the original Java.

---
<a name="invoke"></a>
## BeforeInvoke
> ### Overview
> <table> 
> <tr><td nowrap><b>Short name</b></td><td><tt>INVOKE</tt></td></tr>
> <tr><td><b>Full name</b></td><td><tt>org.spongepowered.asm.mixin.injection.points.BeforeInvoke</tt></td></tr>
> <tr><td><b>Options</b></td><td>
> <dl>
> <dt>target</dt><dd>the invocation to target, must be fully-qualified if remapped</dd>
> <dt>ordinal</dt><dd>the ordinal index of the matching invocation to select (selects all if omitted)</dd>
> </dl>
> </td></tr>
> <tr><td><b>Arguments</b></td><td>
> <dl>
> <dt><tt>boolean</tt> log</dt><dd>produces verbose output in the console as the injector scans a method, useful for diagnosing injectors which are behaving incorrectly or in unexpected ways</dd>
> </dl>
> </td></tr>
> </table>
> 
> ### Description
> This injection point searches for *invoke* instructions within the target instruction list and returns instructions which match the criteria. `target` should be a parsable [MemberInfo](http://jenkins.liteloader.com/job/Mixin/javadoc/index.html?org/spongepowered/asm/mixin/injection/struct/MemberInfo.html) which specifies an invocation to search for (omitting `target` will return all invoke instructions in the target). The `ordinal` specifies the index of the invocation to select, if omitted then all matching invocations are returned.
> ### Notes
> The `ordinal` value selects *within the instructions matched by `target`*, so if there are 4 invoke instructions in the target method, but only 2 match the value specified in target, then specifying `ordinal=1` selects the second instruction matching `target` not the second invocation in the method. In other words, `target` is always applied before `ordinal`.

---
<a name="invokestring"></a>
## BeforeStringInvoke
> ### Overview
> <table> 
> <tr><td nowrap><b>Short name</b></td><td><tt>INVOKE_STRING</tt></td></tr>
> <tr><td><b>Full name</b></td><td><tt>org.spongepowered.asm.mixin.injection.points.BeforeStringInvoke</tt></td></tr>
> <tr><td><b>Options</b></td><td>
> <dl>
> <dt>target</dt><dd>the invocation to target, must be fully-qualified if remapped</dd>
> <dt>ordinal</dt><dd>the ordinal index of the matching invocation to select (selects all if omitted)</dd>
> </dl>
> </td></tr>
> <tr><td><b>Arguments</b></td><td>
> <dl>
> <dt><tt>string</tt> ldc</dt><dd>constant value to match, see description</dd>
> <dt><tt>boolean</tt> log</dt><dd>produces verbose output in the console as the injector scans a method, useful for diagnosing injectors which are behaving incorrectly or in unexpected ways</dd>
> </dl>
> </td></tr>
> </table>
> 
> ### Description
> Like [BeforeInvoke](#invoke), this injection point searches for *invoke* instructions within the target instruction list and returns instructions which match the criteria. This specialised version will only match methods which accept a single `String` argument and return `void`, the string itself must be a literal string and is matched as part of the query process.
>
> The primary purpose of this query is to match specific invocations of `Profiler::startSection` and similar methods which accept a literal string.
>  
> The string constant to match should be specified using the named argument `ldc`.
> ### Notes
> This query can only be used to match invocations where the argument is passed as a `String` literal.
> 
> See notes in [BeforeInvoke](#invoke) regarding the application order of `target` and `ordinal`

---
<a name="invokeassign"></a>
## AfterInvoke
> ### Overview
> <table> 
> <tr><td nowrap><b>Short name</b></td><td><tt>INVOKE_ASSIGN</tt></td></tr>
> <tr><td><b>Full name</b></td><td><tt>org.spongepowered.asm.mixin.injection.points.AfterInvoke</tt></td></tr>
> <tr><td><b>Options</b></td><td>
> <dl>
> <dt>target</dt><dd>the invocation to target, must be a non-void return type and must be fully-qualified if remapped</dd>
> <dt>ordinal</dt><dd>the ordinal index of the matching invocation to select (selects all if omitted)</dd>
> </dl>
> </td></tr>
> <tr><td><b>Arguments</b></td><td>
> <dl>
> <dt><tt>boolean</tt> log</dt><dd>produces verbose output in the console as the injector scans a method, useful for diagnosing injectors which are behaving incorrectly or in unexpected ways</dd>
> </dl>
> </td></tr>
> </table>
> 
> ### Description
> Like `BeforeInvoke`, this injection point searches for *invoke* instructions within the target instruction list and returns instructions which match the criteria. However the method targetted *must* return a value. If this condition is met then the injection point returns the instruction immediately following the invocation. If the invocation is immediately followed by a `STORE ` instruction (eg. the result of the invocation is stored in a local variable) then the injection point returns the instruction *immediately following* the `STORE` instruction.
> ### Notes
> This injection point selects candidate instructions in exactly the same way as `BeforeInvoke` so the considerations are the same.

---
<a name="field"></a>
## BeforeFieldAccess
> ### Overview
> <table> 
> <tr><td nowrap><b>Short name</b></td><td><tt>FIELD</tt></td></tr>
> <tr><td><b>Full name</b></td><td><tt>org.spongepowered.asm.mixin.injection.points.BeforeFieldAccess</tt></td></tr>
> <tr><td><b>Options</b></td><td>
> <dl>
> <dt>target</dt><dd>the field access to target, must be fully-qualified if remapped</dd>
> <dt>opcode</dt><dd>the instruction opcode to search for (must be one of <tt>GETSTATIC</tt>, <tt>PUTSTATIC</tt>, <tt>GETFIELD</tt> or <tt>PUTFIELD</tt>), matches all field accesses if not specified</dd>
> <dt>ordinal</dt><dd>the ordinal index of the field access to select (or all if omitted)</dd>
> </dl>
> </td></tr>
> <tr><td><b>Arguments</b></td><td>
> <dl>
> <dt><tt>boolean</tt> log</dt><dd>produces verbose output in the console as the injector scans a method, useful for diagnosing injectors which are behaving incorrectly or in unexpected ways</dd>
> </dl>
> </td></tr>
> </table>
> 
> ### Description
> This injection point searches for `GETFIELD` and `PUTFIELD` instructions (and their static equivalents) within the target instruction list and returns instructions which match the criteria. `target` should be a parsable [MemberInfo](http://jenkins.liteloader.com/job/Mixin/javadoc/index.html?org/spongepowered/asm/mixin/injection/struct/MemberInfo.html) which specifies an field name to search for (omitting `target` will return all access instructions of the corresponding type in the target). The `ordinal` specifies the index of the instruction to select, if omitted then all matching field access instructions are returned.
> ### Notes
> The `ordinal` value selects *within the instructions matched by `target`*, so if there are 4 field access instructions in the target method, but only 2 match the value specified in `target`, then specifying `ordinal=1` selects the second instruction matching `target` not the second field access in the method. In other words, `target` is always applied before `ordinal`.

---
<a name="new"></a>
## BeforeNew
> ### Overview
> <table> 
> <tr><td nowrap><b>Short name</b></td><td><tt>NEW</tt></td></tr>
> <tr><td><b>Full name</b></td><td><tt>org.spongepowered.asm.mixin.injection.points.BeforeNew</tt></td></tr>
> <tr><td><b>Options</b></td><td>
> <dl>
> <dt>target</dt><dd>A constructor descriptor to remap, the descriptor must consist <b>only</b> of the <i>class name</i> or the <i>class name and constructor signature</i></dd>
> <dt>ordinal</dt><dd>the ordinal index of the NEW opcode to select (or all if omitted)</dd>
> </dl>
> </td></tr>
> <tr><td><b>Arguments</b></td><td>
> <dl>
> <dt><tt>String</tt> class</dt><dd>alternative to <tt>target</tt> for backwards compatibility (<tt>NEW</tt> originally only supported this argument). Identical to <tt>target</tt>, specify only one or the other</dd>
> </dl>
> </td></tr>
> </table>
> 
> ### Description
> This injection point searches for `NEW` instructions within the target instruction list and returns instructions which match the criteria. If `target` is specified then only `NEW` instructions for the specified type are returned. If the `target` includes a method signature (which **must** specify void (`V`) as the return type) then only `NEW` instructions followed by an <tt>INVOKESPECIAL(&lt;init&gt;)</tt> with a matching signature are returned. Note that **the `NEW` instruction is always returned, not the `INVOKESPECIAL`**.
> ### Notes
> Note that like other injection points, `ordinal` applies to the overall result of the other injection point parameters. So if using `target` to identify a subset of `NEW` opcodes, `ordinal` will select with that subset rather than from the entire pool of `NEW` opcodes in the target. In order words, `ordinal` is always applied *last*.

---
<a name="constant"></a>
## BeforeConstant
> ### Overview
> <table> 
> <tr><td nowrap><b>Short name</b></td><td><tt>CONSTANT</tt></td></tr>
> <tr><td><b>Full name</b></td><td><tt>org.spongepowered.asm.mixin.injection.points.BeforeConstant</tt></td></tr>
> <tr><td><b>Options</b></td><td>
> <dl>
> <dt>ordinal</dt><dd>the ordinal index of the NEW opcode to select (or all if omitted)</dd>
> </dl>
> </td></tr>
> <tr><td><b>Arguments</b></td><td>
> <dl>
> <dt><tt>boolean</tt> nullValue</dt><dd>Set this value to <tt>true</tt> to match <tt>null</tt> literals in the method body</dd>
> <dt><tt>int</tt> intValue</dt><dd>Set this value to an integer literal to match in the method body. Note that it may be necessary to also set the <tt>expandZeroConditions</tt> argument if you wish to match literal zeroes which form part of a conditional expression.</dd>
> <dt><tt>float</tt> floatValue</dt><dd>Set this value to a float literal to match in the method body.</dd>
> <dt><tt>long</tt> longValue</dt><dd>Set this value to a long literal to match in the method body.</dd>
> <dt><tt>double</tt> doubleValue</dt><dd>Set this value to a double literal to match in the method body.</dd>
> <dt><tt>String</tt> stringValue</dt><dd>Set this value to a literal String value to match in the method body.</dd>
> <dt><tt>String</tt> class</dt><dd>Set this to a fully-qualified class name to match a <tt>Class</tt> literal in the method body</dd>
> <dt><tt>boolean</tt> log</dt><dd>Set this value to <tt>true</tt> to emit logging information when applying this injection point query</dd>
> <dt><tt>String</tt> expandZeroConditions</dt><dd>Whilst most constants can be located in the compiled method with relative ease, there exists a special case when a zero is used in a conditional expression. For example:<blockquote><code>if (x >= 0)</code></blockquote>This special case occurs because java includes explicit instructions for this type of comparison, and thus the compiled code might look more like this:<blockquote><code>if (x.isGreaterThanOrEqualToZero())</code></blockquote>Of course if we know that the constant we are searching for is part of a comparison, then we can explicitly search for the <tt>isGreaterThanOrEqualToZero</tt> and convert it back to the original form in order to redirect it just like any other constant access.<br /><br />To enable this behaviour, you may specify one or more values for this argument based on the type of expression you wish to expand. Since the Java compiler is wont to compile certain expressions as the <i>inverse</i> of their source-level counterparts (eg. compiling a <i>do this if greater than</i> structure to a <i>ignore this if less than or equal</i> structure); specifying a particular expression type implicitly includes the inverse expression as well.<br /><br />It is worth noting that the effect on ordinals may be hard to predict, and thus care should be taken to ensure that the selected injection points match the expected locations.<br /><br />Specifying this option has the following effects:<br /><br /><ul><li>Matching conditional opcodes in the target method are identified for injection candidacy.</li><li>An <tt>intValue</tt> of <tt>0</tt> is implied and does not need to be explicitly defined.</li><li>However, explicitly specifying an <tt>intValue</tt> of <tt>0</tt> will cause this selector to also match explicit <tt>0</tt> constants in the method body as well.</li></ul>To specify values for this key, separate values of <tt>Condition</tt> with commas or spaces, eg:<blockquote><code>"expandZeroConditions=LESS_THAN_ZERO,GREATER_THAN_ZERO"</code></blockquote></dd>
> </dl>
> </td></tr>
> </table>
> 
> ### Description
> This injection point searches for literal values (constants) within the target instruction list and returns instructions which match the criteria. Note that all of the discriminator arguments are mutually exclusive and *only one* discriminator should be specified. Specifying more than one discriminator argument will raise an exception.
> ### Notes
> Note that like other injection points, `ordinal` applies to the overall result of the other injection point parameters. In order words, `ordinal` is always applied *last*.
