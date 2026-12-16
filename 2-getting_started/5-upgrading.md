# Upgrading

## Basics

ABCpdf 14 is a new version completely independent of the old. It incorporates the ABCpdf2, ABCpdf3, ABCpdf4, ABCpdf5, ABCpdf6, ABCpdf7, ABCpdf8, ABCpdf9, ABCpdf10, ABCpdf11, ABCpdf12 and ABCpdf13 namespaces so that you can upgrade with minimal changes to your code. When you want to take advantage of the new features, simply reference the new name.

Simply replace...

```csharp
using WebSupergoo.ABCpdf13;
```

with...

```csharp
using WebSupergoo.ABCpdf14;
```

## Changes

ABCpdf is fully backward compatible. Although extensive changes have been made to the core engine, we check that these changes produce results that are compatible with previous versions.

There are some minor differences in behavior between the ABCpdf13 and ABCpdf14 namespaces.

The new ABCChrome146 HTML conversion engine is our new default as it is faster, more compliant and more secure than the previous one. If your HTML conversions rely on specific output styles created by the previous default engines - eg ABCChrome86 - you will want to use the following line of code after creating any Doc object, after calling Doc.Read and after calling Doc.Clear.

```csharp
doc.HtmlOptions.Engine = EngineType.Chrome86;
```

The [XSettings.InstallLicense](../5-abcpdf/xsettings/1-methods/installlicense.md), [XSettings.InstallRedistributionLicense](../5-abcpdf/xsettings/1-methods/installredistributionlicense.md), [XSettings.InstallSystemLicense](../5-abcpdf/xsettings/1-methods/installsystemlicense.md) and [XSettings.InstallTrialLicense](../5-abcpdf/xsettings/1-methods/installtriallicense.md) now throw an exception in the case of failure. We changed the behavior here, as many clients were not checking the return value and so any license installation failures would fail silently. If you are relying on the old behavior there are overloads which take a boolean throwOnFailure property which you can set to false.

The [Doc.SaveOptions.Compact](../5-abcpdf/xsaveoptions/2-properties/compact.md) property automatically reduces PDF file size by flattening page contents. However if you save IDs from content addition methods like [Doc.AddText](../5-abcpdf/doc/1-methods/addtext.md), then call [Doc.Save](../5-abcpdf/doc/1-methods/save.md) then use those IDs to reference the content items, you will wish to disable it because flattening invalidates those IDs. This need is uncommon, so the default works perfectly in most cases.

The [XReadOptions.DefaultRect](../5-abcpdf/xreadoptions/2-properties/defaultrect.md) property previously had nonstandard behavior: setting it to null would insert a default sized rectangle instead of remaining null. This has now been fixed to behave as developers expect, so setting it to null actually makes it null.

When using ABCpdf to import Flash or SWF files we now prefer our custom SwfVector [ReadModule](../5-abcpdf/xreadoptions/2-properties/1-readmodule.md). If you want to use the old native Flash module instead you can select it by specifying the FlashNative ReadModule which reverts to the legacy Adobe dependent parser.

Object stream compression was previously disabled by default. It is now enabled, delivering leaner PDFs by grouping many small objects into a single compressed stream. However if you must comply with legacy standards like PDF/A-1 (which predates object streams) or rely on older or homegrown tools that cannot parse compressed object structures, you may wish to set the [Doc.SaveOptions.CompressObjects](../5-abcpdf/xsaveoptions/2-properties/compressobjects.md) property to false.

Most developers will be unaware of the PDFException class since it has always been carefully hidden from view. However if you have uncovered it then you should be aware of some changes. PDFException now inherits from Exception rather than from AppException so if your code catches AppException you may need to update your exception handlers. We also now throw standard .NET exceptions (e.g. ArgumentNullException) in many cases instead of PDFException. Do not rely on PDFException being thrown for specific errors – check your exception handling logic. To ease migration you can set PDFException.Prefer to true to revert to the legacy behavior.

## Changes in 14.1

ABCpdf 14.1 includes the following changes in behavior. They apply if you are upgrading from ABCpdf 14.0 as well as from earlier versions.

The new [XHtmlOptions.AllowedSchemes](../5-abcpdf/xhtmloptions/2-properties/allowedschemes.md) property restricts the URL schemes which may be used for HTML conversion. By default only http, https, file, data and blob are allowed. If you convert URLs which use other schemes - for example ftp, about:blank or MSHTML schemes like mk: - you will need to add them. With the ABCChrome engines it also applies to what the page loads, so frames, images and other resources using schemes which are not allowed are left out. See the property documentation for details.

On Linux ABCpdf now holds its temporary files in /tmp/ABCpdf-\<uid>, a directory private to the account ABCpdf runs as, rather than in the shared /tmp/ABCpdf. If you have anything which refers to the old location - for example tmpfiles.d rules, AppArmor or SELinux policies, or scripts - you will need to update it. If you need the old behavior you can set the IPCSecurity [low level override](../3-concepts/d-registrykeys.md) to 2. See [Security - Temporary Files](../3-concepts/1-security.md#tempfiles).

When text shaping is not used, [kerning](../5-abcpdf/xtextstyle/2-properties/kerning.md) now uses the kerning in the font's OpenType GPOS table as well as the older TrueType kern table. Fonts which hold their kerning only in the GPOS table - for example Roboto and Bahnschrift - now kern, and fonts which have both tables may kern slightly differently. Because kerning changes the width of text, line breaks may also change. If you need the previous layout you can set the GposKerning [low level override](../3-concepts/d-registrykeys.md#gposkerning) to 0.

In the [Elements](../9-abcpdf.elements/01-base/1086-element/index.md) namespace some properties which returned a plain Element now return a specific class: [FontDescriptorElement.EntryStyle](../9-abcpdf.elements/09-text/1289-fontdescriptorelement/2-properties/23-entrystyle.md) ([FontStyleElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/09-text/2095-fontstyleelement/default.htm)), [FontDescriptorElement.EntryFD](../9-abcpdf.elements/09-text/1289-fontdescriptorelement/2-properties/25-entryfd.md) (DictElement<[FontDescriptorMetricsElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/09-text/2094-fontdescriptormetricselement/default.htm)>), [SignatureFieldSeedValueElement.EntryMDP](../9-abcpdf.elements/12-interactive/1455-signaturefieldseedvalueelement/2-properties/07-entrymdp.md) ([SignatureFieldMDPElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/12-interactive/2096-signaturefieldmdpelement/default.htm)) and [SignatureElement.EntryProp_Build](../9-abcpdf.elements/12-interactive/1475-signatureelement/2-properties/16-entryprop_build.md) ([SignatureBuildPropertiesElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/12-interactive/2097-signaturebuildpropertieselement/default.htm)). Code which reads these properties is unaffected, but code which assigns a plain Element to them will need to use the specific class. Validation is also more precise: a signature's Prop_Build dictionary is now validated, entries of the document information, Extensions and named destination dictionaries now report their correct PDF versions, and a missing P entry in a public-key encryption dictionary is reported only for documents before PDF 2.0, which removed it. [ElementFactories.AutodetectFactory](../9-abcpdf.elements/01-base/0005-elementfactories/1-methods/01-autodetectfactory.md) now recognizes more dictionaries which lack a Type or Subtype entry, such as outline items, beads and interactive forms. A dictionary whose Subtype or S entry is not a known annotation, action or font type is no longer guessed to be one, and a document part GoToDp action is now recognized. The new [NoOpActionElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/12-interactive/2099-noopactionelement/default.htm) and [SetStateActionElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/12-interactive/2100-setstateactionelement/default.htm) classes represent the obsolete PDF 1.2 no-op and set-state actions, which were previously reported as invalid, and the new [TrapRegionElement](https://www.websupergoo.com/helppdfnet/source/9-abcpdf.elements/14-document/2101-trapregionelement/default.htm) class represents the trap regions referenced by a trap network. [Element.GetEntryVersion](../9-abcpdf.elements/01-base/1086-element/1-methods/04-getentryversion.md) now reports the PDF version in which each entry was introduced, where it previously reported PDF 1.0 for many, and the version of the object itself for entries such as an annotation's Subtype. More entries are flagged PDF20Deprecated, and the new PDF12Deprecated, PDF13Deprecated and PDF15Deprecated flags mark entries which were deprecated in earlier versions. [Element.Validate](../9-abcpdf.elements/01-base/1086-element/1-methods/05-validate.md) now checks many more of the rules in ISO 32000-2, such as allowed values and ranges, entries which are required only in certain circumstances, array lengths and entries which must be direct or indirect, so documents which validated cleanly before may now report problems. A few checks have been corrected: a negative pattern XStep or YStep is no longer reported, an image with a Mask entry no longer needs a BitsPerComponent of 1, a BitsPerFlag of 4 or 8 is accepted for type 6 and 7 shadings, an N of zero is accepted for orthographic projections, a negative leader line length LL is no longer reported for line annotations, the Create, Delete, Modify and Import values of a UR transform EF entry, the format-specific and PDF 2.0 structure attribute owners (such as XML-1.00, HTML-5.00, CSS-3 and Artifact) and the deprecated Identity signature transform method are no longer reported, and a direct object where an indirect one is required is now reported without stopping the rest of the validation.
