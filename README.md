Last updated: 2026-12-07

# مكتبة p4p للغة APL

مكتبة p4p للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `p4p`.

## التثبيت

```
عمار مكتبة تحميل p4p
```

أو من داخل مشروعك:

```apl
استورد p4p
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `p4p`، فلازم تكون متسطبة:

```
pip install p4p
```

## الكلمات اللي بتضيفها

**221 عنصراً عربياً** (الدوال: 215، الثوابت: 6).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ب_4_ب_اس_ليب_بفليست_PV_قائمة` | `p4p.asLib.pvlist.PVList` | دالة |
| `ب_4_ب_اس_ليب_بفليست_PV_قائمة_كومبوت` | `p4p.asLib.pvlist.PVList.compute` | دالة |
| `ب_4_ب_اس_ليب_ليكس_ACF_خطأ` | `p4p.asLib.lex.ACFError` | دالة |
| `ب_4_ب_اس_ليب_ليكس_ت_INP` | `p4p.asLib.lex.t_INP` | دالة |
| `ب_4_ب_اس_ليب_ليكس_ت_KW` | `p4p.asLib.lex.t_KW` | دالة |
| `ب_4_ب_اس_ليب_ليكس_ت_بار_نص` | `p4p.asLib.lex.t_bare_STRING` | دالة |
| `ب_4_ب_اس_ليب_ليكس_ت_خطأ` | `p4p.asLib.lex.t_error` | دالة |
| `ب_4_ب_اس_ليب_ليكس_ت_كوتيد_نص` | `p4p.asLib.lex.t_quoted_STRING` | دالة |
| `ب_4_ب_اس_ليب_ليكس_ت_كومينت` | `p4p.asLib.lex.t_comment` | دالة |
| `ب_4_ب_اس_ليب_ليكس_ت_ينتيجير` | `p4p.asLib.lex.t_INTEGER` | دالة |
| `ب_4_ب_اس_ليب_ليكس_ت_يول` | `p4p.asLib.lex.t_eol` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_اسج_رول` | `p4p.asLib.yacc.p_asg_rule` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_اسج_ينب` | `p4p.asLib.yacc.p_asg_inp` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_بودي` | `p4p.asLib.yacc.p_body` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_بودي_يمبتي` | `p4p.asLib.yacc.p_body_empty` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_تراب` | `p4p.asLib.yacc.p_trap` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_تراب_يمبتي` | `p4p.asLib.yacc.p_trap_empty` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_توب_عناصر` | `p4p.asLib.yacc.p_top_items` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_خطأ` | `p4p.asLib.yacc.p_error` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_رأس` | `p4p.asLib.yacc.p_head` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_عنصر` | `p4p.asLib.yacc.p_item` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_قائمة_ألحق` | `p4p.asLib.yacc.p_list_append` | دالة |
| `ب_4_ب_اس_ليب_ياك_ب_قائمة_واحد` | `p4p.asLib.yacc.p_list_one` | دالة |
| `ب_4_ب_اس_ليب_ياك_بارس` | `p4p.asLib.yacc.parse` | دالة |
| `ب_4_ب_اس_ليب_ينجين` | `p4p.asLib.Engine` | دالة |
| `ب_4_ب_اس_ليب_ينجين_إنشاء` | `p4p.asLib.Engine.create` | دالة |
| `ب_4_ب_اس_ليب_ينجين_بارس` | `p4p.asLib.Engine.parse` | دالة |
| `ب_4_ب_اس_ليب_ينجين_ريبورت` | `p4p.asLib.Engine.report` | دالة |
| `ب_4_ب_اس_ليب_ينجين_ريسولف_هاج` | `p4p.asLib.Engine.resolve_hag` | دالة |
| `ب_4_ب_بفا_فيرسيون` | `p4p.pvaVersion` | دالة |
| `ب_4_ب_بفد_فيرسيون` | `p4p.pvdVersion` | دالة |
| `ب_4_ب_جو_GW_إحصاءات` | `p4p.gw.GWStats` | دالة |
| `ب_4_ب_جو_GW_إحصاءات_بيندتو` | `p4p.gw.GWStats.bindto` | دالة |
| `ب_4_ب_جو_GW_إحصاءات_حدّث_إحصاءات` | `p4p.gw.GWStats.update_stats` | دالة |
| `ب_4_ب_جو_GW_إحصاءات_سويب` | `p4p.gw.GWStats.sweep` | دالة |
| `ب_4_ب_جو_GW_هاندلير` | `p4p.gw.GWHandler` | دالة |
| `ب_4_ب_جو_GW_هاندلير_اس_تيست` | `p4p.gw.GWHandler.asTest` | دالة |
| `ب_4_ب_جو_GW_هاندلير_اس_ديبوج` | `p4p.gw.GWHandler.asDebug` | دالة |
| `ب_4_ب_جو_GW_هاندلير_اوديت` | `p4p.gw.GWHandler.audit` | دالة |
| `ب_4_ب_جو_GW_هاندلير_تيست_تشانيل` | `p4p.gw.GWHandler.testChannel` | دالة |
| `ب_4_ب_جو_GW_هاندلير_سويب` | `p4p.gw.GWHandler.sweep` | دالة |
| `ب_4_ب_جو_GW_هاندلير_ماك_تشانيل` | `p4p.gw.GWHandler.makeChannel` | دالة |
| `ب_4_ب_جو_اب` | `p4p.gw.App` | دالة |
| `ب_4_ب_جو_اب_شغّل` | `p4p.gw.App.run` | دالة |
| `ب_4_ب_جو_اب_نوم` | `p4p.gw.App.sleep` | دالة |
| `ب_4_ب_جو_تابل_بويلدير` | `p4p.gw.TableBuilder` | دالة |
| `ب_4_ب_جو_تابل_بويلدير_وراب` | `p4p.gw.TableBuilder.wrap` | دالة |
| `ب_4_ب_جو_تابل_بويلدير_ونوراب` | `p4p.gw.TableBuilder.unwrap` | دالة |
| `ب_4_ب_جو_تيست_تشانيل` | `p4p.gw.TestChannel` | دالة |
| `ب_4_ب_جو_تيست_تشانيل_اكسيس` | `p4p.gw.TestChannel.access` | دالة |
| `ب_4_ب_جو_جلود` | `p4p.gw.jload` | دالة |
| `ب_4_ب_جو_جيتارجس` | `p4p.gw.getargs` | دالة |
| `ب_4_ب_جو_ريدنبروك` | `p4p.gw.readnproc` | دالة |
| `ب_4_ب_جو_ريف_ادابتير` | `p4p.gw.RefAdapter` | دالة |
| `ب_4_ب_جو_ريف_ادابتير_وراب` | `p4p.gw.RefAdapter.wrap` | دالة |
| `ب_4_ب_جو_ريف_ادابتير_ونوراب` | `p4p.gw.RefAdapter.unwrap` | دالة |
| `ب_4_ب_جو_كومينت_سوب` | `p4p.gw.comment_sub` | دالة |
| `ب_4_ب_جو_مين` | `p4p.gw.main` | دالة |
| `ب_4_ب_جو_وريكال` | `p4p.gw.uricall` | دالة |
| `ب_4_ب_ربك_MASAR_ديسباتشير` | `p4p.rpc.MASARDispatcher` | دالة |
| `ب_4_ب_ربك_MASAR_ديسباتشير_جلب_ميثود_اسم_ارجس` | `p4p.rpc.MASARDispatcher.getMethodNameArgs` | دالة |
| `ب_4_ب_ربك_NTURI_ديسباتشير` | `p4p.rpc.NTURIDispatcher` | دالة |
| `ب_4_ب_ربك_NTURI_ديسباتشير_جلب_ميثود_اسم_ارجس` | `p4p.rpc.NTURIDispatcher.getMethodNameArgs` | دالة |
| `ب_4_ب_ربك_RPC_بروكسي_أساس` | `p4p.rpc.RPCProxyBase` | دالة |
| `ب_4_ب_ربك_RPC_ديسباتشير_أساس` | `p4p.rpc.RPCDispatcherBase` | دالة |
| `ب_4_ب_ربك_RPC_ديسباتشير_أساس_تيست_تشانيل` | `p4p.rpc.RPCDispatcherBase.testChannel` | دالة |
| `ب_4_ب_ربك_RPC_ديسباتشير_أساس_جلب_ميثود_اسم_ارجس` | `p4p.rpc.RPCDispatcherBase.getMethodNameArgs` | دالة |
| `ب_4_ب_ربك_RPC_ديسباتشير_أساس_ربك` | `p4p.rpc.RPCDispatcherBase.rpc` | دالة |
| `ب_4_ب_ربك_RPC_ديسباتشير_أساس_ماك_تشانيل` | `p4p.rpc.RPCDispatcherBase.makeChannel` | دالة |
| `ب_4_ب_ربك_ربك` | `p4p.rpc.rpc` | دالة |
| `ب_4_ب_ربك_ربكال` | `p4p.rpc.rpccall` | دالة |
| `ب_4_ب_ربك_ربكبروكسي` | `p4p.rpc.rpcproxy` | دالة |
| `ب_4_ب_ربك_كويك_RPC_سيرفير` | `p4p.rpc.quickRPCServer` | دالة |
| `ب_4_ب_سيرفير_احذف_بروفيدير` | `p4p.server.removeProvider` | دالة |
| `ب_4_ب_سيرفير_اسينسيو_شاريد_PV` | `p4p.server.asyncio.SharedPV` | دالة |
| `ب_4_ب_سيرفير_اسينسيو_شاريد_PV_أغلق` | `p4p.server.asyncio.SharedPV.close` | دالة |
| `ب_4_ب_سيرفير_امسح_بروفيديرس` | `p4p.server.clearProviders` | دالة |
| `ب_4_ب_سيرفير_ثريد_شاريد_PV` | `p4p.server.thread.SharedPV` | دالة |
| `ب_4_ب_سيرفير_ثريد_شاريد_PV_أغلق` | `p4p.server.thread.SharedPV.close` | دالة |
| `ب_4_ب_سيرفير_ديناميك_بروفيدير` | `p4p.server.DynamicProvider` | دالة |
| `ب_4_ب_سيرفير_راو_سيرف_وب_وراب` | `p4p.server.raw.ServOpWrap` | دالة |
| `ب_4_ب_سيرفير_راو_سيرف_وب_وراب_دون` | `p4p.server.raw.ServOpWrap.done` | دالة |
| `ب_4_ب_سيرفير_راو_سيرف_وب_وراب_قيمة` | `p4p.server.raw.ServOpWrap.value` | دالة |
| `ب_4_ب_سيرفير_راو_شاريد_PV` | `p4p.server.raw.SharedPV` | دالة |
| `ب_4_ب_سيرفير_راو_شاريد_PV_افتح` | `p4p.server.raw.SharedPV.open` | دالة |
| `ب_4_ب_سيرفير_راو_شاريد_PV_بوست` | `p4p.server.raw.SharedPV.post` | دالة |
| `ب_4_ب_سيرفير_راو_شاريد_PV_كورينت` | `p4p.server.raw.SharedPV.current` | دالة |
| `ب_4_ب_سيرفير_راو_هاندلير` | `p4p.server.raw.Handler` | دالة |
| `ب_4_ب_سيرفير_راو_هاندلير_بوت` | `p4p.server.raw.Handler.put` | دالة |
| `ب_4_ب_سيرفير_راو_هاندلير_ربك` | `p4p.server.raw.Handler.rpc` | دالة |
| `ب_4_ب_سيرفير_راو_هاندلير_عند_آخر_ديسكونيكت` | `p4p.server.raw.Handler.onLastDisconnect` | دالة |
| `ب_4_ب_سيرفير_راو_هاندلير_عند_أول_كونيكت` | `p4p.server.raw.Handler.onFirstConnect` | دالة |
| `ب_4_ب_سيرفير_ستاتيك_بروفيدير` | `p4p.server.StaticProvider` | دالة |
| `ب_4_ب_سيرفير_سيرفير` | `p4p.server.Server` | دالة |
| `ب_4_ب_سيرفير_سيرفير_إيقاف` | `p4p.server.Server.stop` | دالة |
| `ب_4_ب_سيرفير_سيرفير_فوريفير` | `p4p.server.Server.forever` | دالة |
| `ب_4_ب_سيرفير_سيرفير_كونف` | `p4p.server.Server.conf` | دالة |
| `ب_4_ب_سيرفير_كلي_بويلد_ميلبوكس` | `p4p.server.cli.buildMailbox` | دالة |
| `ب_4_ب_سيرفير_كلي_جيتارجس` | `p4p.server.cli.getargs` | دالة |
| `ب_4_ب_سيرفير_كلي_مين` | `p4p.server.cli.main` | دالة |
| `ب_4_ب_سيرفير_ينستال_بروفيدير` | `p4p.server.installProvider` | دالة |
| `ب_4_ب_ضبط_ديبوج` | `p4p.set_debug` | دالة |
| `ب_4_ب_غلاف_اتحاد` | `p4p.wrapper.Union` | دالة |
| `ب_4_ب_غلاف_اتحاد_اري` | `p4p.wrapper.UnionArray` | دالة |
| `ب_4_ب_غلاف_ستروكت` | `p4p.wrapper.Struct` | دالة |
| `ب_4_ب_غلاف_ستروكت_اري` | `p4p.wrapper.StructArray` | دالة |
| `ب_4_ب_غلاف_قيمة` | `p4p.wrapper.Value` | دالة |
| `ب_4_ب_غلاف_قيمة_اس_ضبط` | `p4p.wrapper.Value.asSet` | دالة |
| `ب_4_ب_غلاف_قيمة_امسح` | `p4p.wrapper.Value.clear` | دالة |
| `ب_4_ب_غلاف_قيمة_تشانجيد` | `p4p.wrapper.Value.changed` | دالة |
| `ب_4_ب_غلاف_قيمة_تشانجيد_ضبط` | `p4p.wrapper.Value.changedSet` | دالة |
| `ب_4_ب_غلاف_قيمة_مفاتيح` | `p4p.wrapper.Value.keys` | دالة |
| `ب_4_ب_غلاف_نوع` | `p4p.wrapper.Type` | دالة |
| `ب_4_ب_غلاف_نوع_عناصر` | `p4p.wrapper.Type.items` | دالة |
| `ب_4_ب_غلاف_نوع_قيم` | `p4p.wrapper.Type.values` | دالة |
| `ب_4_ب_كلينت_اسينسيو_تيميساوت` | `p4p.client.asyncio.timesout` | دالة |
| `ب_4_ب_كلينت_اسينسيو_سوبسكريبتيون` | `p4p.client.asyncio.Subscription` | دالة |
| `ب_4_ب_كلينت_اسينسيو_سوبسكريبتيون_أغلق` | `p4p.client.asyncio.Subscription.close` | دالة |
| `ب_4_ب_كلينت_اسينسيو_سوبسكريبتيون_انتظار_كلوسيد` | `p4p.client.asyncio.Subscription.wait_closed` | دالة |
| `ب_4_ب_كلينت_اسينسيو_كونتيكست` | `p4p.client.asyncio.Context` | دالة |
| `ب_4_ب_كلينت_اسينسيو_كونتيكست_بوت` | `p4p.client.asyncio.Context.put` | دالة |
| `ب_4_ب_كلينت_اسينسيو_كونتيكست_جلب` | `p4p.client.asyncio.Context.get` | دالة |
| `ب_4_ب_كلينت_اسينسيو_كونتيكست_ربك` | `p4p.client.asyncio.Context.rpc` | دالة |
| `ب_4_ب_كلينت_اسينسيو_كونتيكست_مونيتور` | `p4p.client.asyncio.Context.monitor` | دالة |
| `ب_4_ب_كلينت_ثريد_سوبسكريبتيون` | `p4p.client.thread.Subscription` | دالة |
| `ب_4_ب_كلينت_ثريد_سوبسكريبتيون_أغلق` | `p4p.client.thread.Subscription.close` | دالة |
| `ب_4_ب_كلينت_ثريد_كونتيكست` | `p4p.client.thread.Context` | دالة |
| `ب_4_ب_كلينت_ثريد_كونتيكست_أغلق` | `p4p.client.thread.Context.close` | دالة |
| `ب_4_ب_كلينت_ثريد_كونتيكست_بوت` | `p4p.client.thread.Context.put` | دالة |
| `ب_4_ب_كلينت_ثريد_كونتيكست_جلب` | `p4p.client.thread.Context.get` | دالة |
| `ب_4_ب_كلينت_ثريد_كونتيكست_ديسكونيكت` | `p4p.client.thread.Context.disconnect` | دالة |
| `ب_4_ب_كلينت_ثريد_كونتيكست_ربك` | `p4p.client.thread.Context.rpc` | دالة |
| `ب_4_ب_كلينت_ثريد_كونتيكست_مونيتور` | `p4p.client.thread.Context.monitor` | دالة |
| `ب_4_ب_كلينت_راو_افتراضي_بويلدير` | `p4p.client.raw.defaultBuilder` | دالة |
| `ب_4_ب_كلينت_راو_سوبسكريبتيون` | `p4p.client.raw.Subscription` | دالة |
| `ب_4_ب_كلينت_راو_سوبسكريبتيون_اسحب` | `p4p.client.raw.Subscription.pop` | دالة |
| `ب_4_ب_كلينت_راو_سوبسكريبتيون_كومبليت` | `p4p.client.raw.Subscription.complete` | دالة |
| `ب_4_ب_كلينت_راو_كونتيكست` | `p4p.client.raw.Context` | دالة |
| `ب_4_ب_كلينت_راو_كونتيكست_أغلق` | `p4p.client.raw.Context.close` | دالة |
| `ب_4_ب_كلينت_راو_كونتيكست_بروفيديرس` | `p4p.client.raw.Context.providers` | دالة |
| `ب_4_ب_كلينت_راو_كونتيكست_بوت` | `p4p.client.raw.Context.put` | دالة |
| `ب_4_ب_كلينت_راو_كونتيكست_جلب` | `p4p.client.raw.Context.get` | دالة |
| `ب_4_ب_كلينت_راو_كونتيكست_ديسكونيكت` | `p4p.client.raw.Context.disconnect` | دالة |
| `ب_4_ب_كلينت_راو_كونتيكست_ربك` | `p4p.client.raw.Context.rpc` | دالة |
| `ب_4_ب_كلينت_راو_كونتيكست_ضبط_ديبوج` | `p4p.client.raw.Context.set_debug` | دالة |
| `ب_4_ب_كلينت_راو_كونتيكست_ماك_ريكويست` | `p4p.client.raw.Context.makeRequest` | دالة |
| `ب_4_ب_كلينت_راو_كونتيكست_مونيتور` | `p4p.client.raw.Context.monitor` | دالة |
| `ب_4_ب_كلينت_راو_مون_هاندلير` | `p4p.client.raw.monHandler` | دالة |
| `ب_4_ب_كلينت_راو_وراب_ريكويست` | `p4p.client.raw.wrapRequest` | دالة |
| `ب_4_ب_كلينت_راو_ونوراب_هاندلير` | `p4p.client.raw.unwrapHandler` | دالة |
| `ب_4_ب_كلينت_كلي_جيتارجس` | `p4p.client.cli.getargs` | دالة |
| `ب_4_ب_كلينت_كلي_مين` | `p4p.client.cli.main` | دالة |
| `ب_4_ب_كلينت_كلي_وب_بوت` | `p4p.client.cli.op_put` | دالة |
| `ب_4_ب_كلينت_كلي_وب_جلب` | `p4p.client.cli.op_get` | دالة |
| `ب_4_ب_كلينت_كلي_وب_ربك` | `p4p.client.cli.op_rpc` | دالة |
| `ب_4_ب_كلينت_كلي_وب_مونيتور` | `p4p.client.cli.op_monitor` | دالة |
| `ب_4_ب_كلينوب` | `p4p.cleanup` | دالة |
| `ب_4_ب_نت_NTURI` | `p4p.nt.NTURI` | دالة |
| `ب_4_ب_نت_NTURI_بويلد_نوع` | `p4p.nt.NTURI.buildType` | دالة |
| `ب_4_ب_نت_NTURI_وراب` | `p4p.nt.NTURI.wrap` | دالة |
| `ب_4_ب_نت_NT_تابل` | `p4p.nt.NTTable` | دالة |
| `ب_4_ب_نت_NT_تابل_بويلد_نوع` | `p4p.nt.NTTable.buildType` | دالة |
| `ب_4_ب_نت_NT_تابل_وراب` | `p4p.nt.NTTable.wrap` | دالة |
| `ب_4_ب_نت_NT_تابل_ونوراب` | `p4p.nt.NTTable.unwrap` | دالة |
| `ب_4_ب_نت_NT_مولتي_تشانيل` | `p4p.nt.NTMultiChannel` | دالة |
| `ب_4_ب_نت_NT_مولتي_تشانيل_بويلد_نوع` | `p4p.nt.NTMultiChannel.buildType` | دالة |
| `ب_4_ب_نت_افتراضي_NT` | `p4p.nt.defaultNT` | دالة |
| `ب_4_ب_نت_بويلد_NT` | `p4p.nt.buildNT` | دالة |
| `ب_4_ب_نت_سكالار_NT_سكالار` | `p4p.nt.scalar.NTScalar` | دالة |
| `ب_4_ب_نت_سكالار_NT_سكالار_اسيجن` | `p4p.nt.scalar.NTScalar.assign` | دالة |
| `ب_4_ب_نت_سكالار_NT_سكالار_بويلد_نوع` | `p4p.nt.scalar.NTScalar.buildType` | دالة |
| `ب_4_ب_نت_سكالار_NT_سكالار_وراب` | `p4p.nt.scalar.NTScalar.wrap` | دالة |
| `ب_4_ب_نت_سكالار_NT_سكالار_ونوراب` | `p4p.nt.scalar.NTScalar.unwrap` | دالة |
| `ب_4_ب_نت_سكالار_نتبول` | `p4p.nt.scalar.ntbool` | دالة |
| `ب_4_ب_نت_سكالار_نتستر` | `p4p.nt.scalar.ntstr` | دالة |
| `ب_4_ب_نت_سكالار_نتسترينجاري` | `p4p.nt.scalar.ntstringarray` | دالة |
| `ب_4_ب_نت_سكالار_نتفلوت` | `p4p.nt.scalar.ntfloat` | دالة |
| `ب_4_ب_نت_سكالار_نتنوميريكاري` | `p4p.nt.scalar.ntnumericarray` | دالة |
| `ب_4_ب_نت_سكالار_نتنوميريكاري_بويلد` | `p4p.nt.scalar.ntnumericarray.build` | دالة |
| `ب_4_ب_نت_سكالار_نتورابيركومون` | `p4p.nt.scalar.ntwrappercommon` | دالة |
| `ب_4_ب_نت_سكالار_نتورابيركومون_توستر` | `p4p.nt.scalar.ntwrappercommon.tostr` | دالة |
| `ب_4_ب_نت_سكالار_نتينت` | `p4p.nt.scalar.ntint` | دالة |
| `ب_4_ب_نت_كلينت_ونورابير` | `p4p.nt.ClientUnwrapper` | دالة |
| `ب_4_ب_نت_كلينت_ونورابير_اسيجن` | `p4p.nt.ClientUnwrapper.assign` | دالة |
| `ب_4_ب_نت_كلينت_ونورابير_وراب` | `p4p.nt.ClientUnwrapper.wrap` | دالة |
| `ب_4_ب_نت_كلينت_ونورابير_ونوراب` | `p4p.nt.ClientUnwrapper.unwrap` | دالة |
| `ب_4_ب_نت_كومون_NT_أساس` | `p4p.nt.common.NTBase` | دالة |
| `ب_4_ب_نت_كومون_NT_أساس_اسيجن` | `p4p.nt.common.NTBase.assign` | دالة |
| `ب_4_ب_نت_كومون_NT_أساس_بويلد_نوع` | `p4p.nt.common.NTBase.buildType` | دالة |
| `ب_4_ب_نت_كومون_NT_أساس_وراب` | `p4p.nt.common.NTBase.wrap` | دالة |
| `ب_4_ب_نت_كومون_NT_أساس_ونوراب` | `p4p.nt.common.NTBase.unwrap` | دالة |
| `ب_4_ب_نت_نداري_NTND_اري` | `p4p.nt.ndarray.NTNDArray` | دالة |
| `ب_4_ب_نت_نداري_NTND_اري_اسيجن` | `p4p.nt.ndarray.NTNDArray.assign` | دالة |
| `ب_4_ب_نت_نداري_NTND_اري_بويلد_نوع` | `p4p.nt.ndarray.NTNDArray.buildType` | دالة |
| `ب_4_ب_نت_نداري_NTND_اري_وراب` | `p4p.nt.ndarray.NTNDArray.wrap` | دالة |
| `ب_4_ب_نت_نداري_NTND_اري_ونوراب` | `p4p.nt.ndarray.NTNDArray.unwrap` | دالة |
| `ب_4_ب_نت_نداري_ترانسلات_ND_اتريبوت` | `p4p.nt.ndarray.translateNDAttribute` | دالة |
| `ب_4_ب_نت_نداري_نتنداري` | `p4p.nt.ndarray.ntndarray` | دالة |
| `ب_4_ب_نت_ونوراب_فقط` | `p4p.nt.UnwrapOnly` | دالة |
| `ب_4_ب_نت_ونوراب_فقط_وراب` | `p4p.nt.UnwrapOnly.wrap` | دالة |
| `ب_4_ب_نت_ينوم_NT_ينوم` | `p4p.nt.enum.NTEnum` | دالة |
| `ب_4_ب_نت_ينوم_NT_ينوم_اسيجن` | `p4p.nt.enum.NTEnum.assign` | دالة |
| `ب_4_ب_نت_ينوم_NT_ينوم_بويلد_نوع` | `p4p.nt.enum.NTEnum.buildType` | دالة |
| `ب_4_ب_نت_ينوم_NT_ينوم_وراب` | `p4p.nt.enum.NTEnum.wrap` | دالة |
| `ب_4_ب_نت_ينوم_NT_ينوم_ونوراب` | `p4p.nt.enum.NTEnum.unwrap` | دالة |
| `ب_4_ب_نت_ينوم_نتينوم` | `p4p.nt.enum.ntenum` | دالة |
| `ب_4_ب_وتيل_ثريديد_ورك_كويوي` | `p4p.util.ThreadedWorkQueue` | دالة |
| `ب_4_ب_وتيل_ثريديد_ورك_كويوي_إيقاف` | `p4p.util.ThreadedWorkQueue.stop` | دالة |
| `ب_4_ب_وتيل_ثريديد_ورك_كويوي_بدء` | `p4p.util.ThreadedWorkQueue.start` | دالة |
| `ب_4_ب_وتيل_ثريديد_ورك_كويوي_تزامن` | `p4p.util.ThreadedWorkQueue.sync` | دالة |
| `ب_4_ب_وتيل_ورك_كويوي` | `p4p.util.WorkQueue` | دالة |
| `ب_4_ب_وتيل_ورك_كويوي_بوش` | `p4p.util.WorkQueue.push` | دالة |
| `ب_4_ب_وتيل_ورك_كويوي_بوش_انتظار` | `p4p.util.WorkQueue.push_wait` | دالة |
| `ب_4_ب_وتيل_ورك_كويوي_هاندل` | `p4p.util.WorkQueue.handle` | دالة |
| `ب_4_ب_وتيل_ورك_كويوي_ينتيروبت` | `p4p.util.WorkQueue.interrupt` | دالة |
| `ب_4_ب_اس_ليب_NONE` | `p4p.asLib.NONE` | ثابت |
| `ب_4_ب_اس_ليب_PUT` | `p4p.asLib.PUT` | ثابت |
| `ب_4_ب_اس_ليب_READ` | `p4p.asLib.READ` | ثابت |
| `ب_4_ب_اس_ليب_RPC` | `p4p.asLib.RPC` | ثابت |
| `ب_4_ب_اس_ليب_WRITE` | `p4p.asLib.WRITE` | ثابت |
| `ب_4_ب_اس_ليب_ونكاتشيد` | `p4p.asLib.UNCACHED` | ثابت |
