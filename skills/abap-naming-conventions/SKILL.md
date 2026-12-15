---
name: abap-naming-conventions
description: Prescriptive naming rules for SAP ABAP — repository objects (classes, interfaces, DDIC, CDS, RAP, packages, programs) and source-code identifiers (variables, parameters, attributes, constants, types, methods, field symbols). Use when creating, reviewing, or renaming any ABAP object or identifier.
---

# ABAP Naming Conventions

Apply these rules when writing, generating, reviewing, or renaming ABAP code and repository objects.

## 0. Precedence

1. **Existing code wins.** If the package or class you are editing already uses a different consistent scheme (e.g. Clean ABAP without prefixes), follow it there. Do not mix schemes in one class or program.
2. **Hard system limits** (section 6) are never negotiable.
3. Otherwise, apply the rules below exactly.

## 1. General rules

- Lowercase `snake_case` for source identifiers; UPPERCASE for repository object names.
- English only. Business terms over technical ones: `sales_order`, not `vbak_data`.
- Max **30 characters** for any source identifier. Shorten the descriptive part, never drop the prefix.
- No meaningless names: `lv_tmp`, `lv_x`, `ls_data`, `lt_tab`, `lo_obj`, `lv_flag`.
- Approved abbreviations only: `id`, `qty`, `amt`, `num`, `msg`, `cfg`, `doc`, `pos`, `org`, `max`, `min`, `cnt`. Spell out everything else.
- One concept → one word across the code base (don't use `customer`, `client`, `partner` for the same thing).
- Exception: loop counters may be `lv_index`; `sy-tabix`/`sy-index` should be copied into a named variable before use.

## 2. Source-code identifiers

### 2.1 Prefix scheme: `<scope><kind>_<name>`

**Scope**

| Letter | Scope |
|---|---|
| `l` | Local (method, form, function module body) |
| `g` | Global in a program / function group TOP include |
| `m` | Class attribute (instance or static) |
| `i` | `IMPORTING` parameter |
| `e` | `EXPORTING` parameter |
| `c` | `CHANGING` parameter |
| `r` | `RETURNING` parameter |

**Kind**

| Letter | Kind | Example declaration |
|---|---|---|
| `v` | Elementary value (incl. `abap_bool`, strings, numbers, dates) | `DATA lv_order_id TYPE vbeln.` |
| `s` | Structure | `DATA ls_order_header TYPE ty_order_header.` |
| `t` | Internal table (incl. ranges) | `DATA lt_order_items TYPE tt_order_items.` |
| `o` | Object reference | `DATA lo_order_reader TYPE REF TO zif_sd_order_reader.` |
| `r` | Data reference | `DATA lr_order TYPE REF TO ty_order.` |
| `x` | Exception object (in `CATCH ... INTO`) | `CATCH zcx_sd_order INTO DATA(lx_order).` |

**Full matrix**

| | Value | Structure | Table | Object ref | Data ref |
|---|---|---|---|---|---|
| Local | `lv_` | `ls_` | `lt_` | `lo_` | `lr_` |
| Global (program) | `gv_` | `gs_` | `gt_` | `go_` | `gr_` |
| Class attribute | `mv_` | `ms_` | `mt_` | `mo_` | `mr_` |
| Importing | `iv_` | `is_` | `it_` | `io_` | `ir_` |
| Exporting | `ev_` | `es_` | `et_` | `eo_` | `er_` |
| Changing | `cv_` | `cs_` | `ct_` | `co_` | `cr_` |
| Returning | `rv_` | `rs_` | `rt_` | `ro_` | `rr_` |

### 2.2 Other identifiers

| Element | Rule | Example |
|---|---|---|
| Local constant | `lc_` | `lc_max_items` |
| Program / class constant | `gc_` | `gc_status_released` |
| Constant group (structure) | `gc_` + plural noun, components without prefix | `gc_order_status-released` |
| Field symbol | `<` + same prefix as a variable + `>` | `<ls_item>`, `<lv_amount>`, `<lt_items>` |
| Inline declaration | Same prefixes | `DATA(lt_items) = ...`, `FIELD-SYMBOL(<ls_item>)` |
| Range table | `lt_` + `_range` suffix | `lt_order_id_range` |
| Local type (elementary/structure) | `ty_` | `ty_order_header` |
| Local table type | `tt_` | `tt_order_items` |
| Selection-screen parameter | `p_` (max 8 chars) | `p_bukrs`, `p_test` |
| Select-option | `s_` (max 8 chars) | `s_vbeln` |
| Selection-screen checkbox / radio | `cb_` / `rb_` (max 8 chars) | `cb_test`, `rb_list` |
| Macro | Avoid. If unavoidable: `mac_` | `mac_add_message` |
| FORM (legacy only) | `f_` + verb | `f_read_orders` |

### 2.3 Boolean variables

Type `abap_bool`; name as a yes/no question; still use the kind prefix `v`:

`lv_is_released`, `mv_has_errors`, `rv_can_be_deleted`, `iv_is_test_run`. Never `lv_flag`, `lv_ok`, `lv_check`.

### 2.4 Methods, events, local classes

| Element | Rule | Example |
|---|---|---|
| Method | `verb_object`, snake_case | `read_order`, `calculate_net_amount`, `validate_customer` |
| Getter / setter | `get_` / `set_` | `get_order_id`, `set_status` |
| Boolean method | `is_` / `has_` / `can_` | `is_released( )`, `has_open_items( )` |
| Factory method | `create` / `create_<variant>` | `create_from_order_id` |
| Event | Past tense | `order_released`, `item_deleted` |
| Event handler | `on_<event>` | `on_order_released` |
| Local class | `lcl_` | `lcl_order_validator` |
| Local interface | `lif_` | `lif_order_repository` |
| Local exception class | `lcx_` | `lcx_invalid_input` |
| Local test class | `ltc_` | `ltc_order_validator` |
| Local test double | `ltd_` | `ltd_order_repository` |
| Test method | Expected behavior, `FOR TESTING` | `rejects_negative_quantity`, `returns_empty_for_unknown_id` |

## 3. Repository objects — classic ABAP / DDIC

`<AREA>` = application or module token (e.g. `SD`, `MM`, `FI`, or a project acronym), fixed per package. Replace `Z` with `Y` or `/NAMESPACE/` when the system requires it; never combine them (`/ACME/CL_...`, not `/ACME/ZCL_...`).

| Object | Pattern | Example | Max len |
|---|---|---|---|
| Package | `Z<AREA>_<NAME>` | `ZSD_ORDER_MGMT` | 30 |
| Global class | `ZCL_<AREA>_<NAME>` | `ZCL_SD_ORDER_READER` | 30 |
| Global interface | `ZIF_<AREA>_<NAME>` | `ZIF_SD_ORDER_READER` | 30 |
| Exception class | `ZCX_<AREA>_<NAME>` | `ZCX_SD_ORDER_NOT_FOUND` | 30 |
| Report / program | `Z<AREA>_R_<NAME>` | `ZSD_R_ORDER_MONITOR` | 40 |
| Include | `<PROGRAM>_<SUFFIX>`: `TOP`, `SEL`, `C01` (classes), `F01` (forms), `O01`/`I01` (PBO/PAI) | `ZSD_R_ORDER_MONITOR_TOP` | 40 |
| Function group | `Z<AREA>_<NAME>` | `ZSD_ORDER_API` | 26 |
| Function module | `Z_<AREA>_<VERB>_<OBJECT>` (RFC: suffix `_RFC`) | `Z_SD_READ_ORDER_RFC` | 30 |
| Transparent table | `Z<AREA>_<NAME>` | `ZSD_ORDER_LOG` | **16** |
| Structure | `ZS_<AREA>_<NAME>` | `ZS_SD_ORDER_HEADER` | 30 |
| Table type | `ZTT_<AREA>_<NAME>` | `ZTT_SD_ORDER_ITEMS` | 30 |
| Data element | `ZDE_<AREA>_<NAME>` | `ZDE_SD_ORDER_PRIORITY` | 30 |
| Domain | `ZDO_<AREA>_<NAME>` | `ZDO_SD_ORDER_PRIORITY` | 30 |
| Search help | `ZSH_<AREA>_<NAME>` | `ZSH_SD_ORDER` | 30 |
| Lock object | `EZ_<TABLE>` (must start with `E`) | `EZ_SD_ORDER_LOG` | 16 |
| Message class | `Z<AREA>_<NAME>` | `ZSD_ORDER` | 20 |
| Transaction code | `Z<AREA>_<NAME>` | `ZSD_ORDER_MON` | 20 |
| Authorization object | `Z_<AREA>_<NAME>` | `Z_SD_ORD` | **10** |
| Number range object | `Z<AREA><NAME>` | `ZSDORDLOG` | **10** |
| BAdI implementation | `Z<AREA>_BI_<NAME>` | `ZSD_BI_ORDER_CHECK` | 30 |
| BAdI implementing class | `ZCL_<AREA>_BI_<NAME>` | `ZCL_SD_BI_ORDER_CHECK` | 30 |
| Enhancement implementation | `Z<AREA>_EI_<NAME>` | `ZSD_EI_ORDER_SAVE` | 30 |

Table fields: semantic English names in ABAP Cloud/new tables (`order_id`, `created_at`); reuse SAP standard data elements where they match. First field of client-dependent tables is `CLIENT` (type `MANDT`).

## 4. Repository objects — CDS and RAP

Follows SAP's Virtual Data Model (VDM) layering. CDS entity names share the DDIC type namespace — no two objects may have the same name.

| Object | Pattern | Example | Max len |
|---|---|---|---|
| Interface / basic view | `ZI_<AREA>_<ENTITY>` | `ZI_SD_SALESORDER` | 30 |
| RAP BO root / transactional view | `ZR_<AREA>_<ENTITY>` | `ZR_SD_SALESORDER` | 30 |
| Consumption / projection view | `ZC_<AREA>_<ENTITY>` | `ZC_SD_SALESORDER` | 30 |
| Private helper view | `ZP_<AREA>_<NAME>` | `ZP_SD_ORDERTOTAL` | 30 |
| Abstract entity (action params) | `ZD_<AREA>_<NAME>` | `ZD_SD_REJECTPARAM` | 30 |
| Custom entity | `ZCE_<AREA>_<NAME>` | `ZCE_SD_EXTORDER` | 30 |
| Value help view | `ZI_<AREA>_<ENTITY>VH` | `ZI_SD_ORDERSTATUSVH` | 30 |
| Legacy DDIC SQL view (`@AbapCatalog.sqlViewName`) | `Z<AREA>V<NAME>` | `ZSDVSORD` | **16** |
| Access control (DCL) | Same as CDS entity | `ZI_SD_SALESORDER` | — |
| Metadata extension | Same as CDS entity | `ZC_SD_SALESORDER` | — |
| Behavior definition | Same as root entity | `ZR_SD_SALESORDER` | — |
| Behavior pool | `ZBP_<ROOT ENTITY>` | `ZBP_R_SD_SALESORDER` | 30 |
| Persistent table (active) | `Z<AREA>_<ENTITY>` | `ZSD_SORD` | 16 |
| Draft table | `<persistent table>_D` | `ZSD_SORD_D` | 16 |
| Service definition | `ZUI_<AREA>_<ENTITY>` (UI) / `ZAPI_<AREA>_<ENTITY>` (API) | `ZUI_SD_SALESORDER` | 30 |
| Service binding | `<SERVICE DEF>_<O4 \| O2>` | `ZUI_SD_SALESORDER_O4` | 26 |

CDS element names: `UpperCamelCase`, business semantics (`SalesOrder`, `CreatedAt`, `NetAmount`). Associations: underscore + target concept (`_Item`, `_Customer`). Compositions in RAP: same rule (`_Item`), parent association `_SalesOrder`.

Behavior pool local handler classes: `lhc_<entity>`; saver: `lsc_<root entity>`.

## 5. Worked example

```abap
CLASS zcl_sd_order_validator DEFINITION PUBLIC FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    CONSTANTS gc_max_items TYPE i VALUE 999.

    TYPES: BEGIN OF ty_order_item,
             item_id  TYPE posnr,
             quantity TYPE kwmeng,
           END OF ty_order_item,
           tt_order_items TYPE STANDARD TABLE OF ty_order_item WITH EMPTY KEY.

    METHODS constructor
      IMPORTING io_order_reader TYPE REF TO zif_sd_order_reader.

    METHODS is_valid
      IMPORTING iv_order_id        TYPE vbeln
      RETURNING VALUE(rv_is_valid) TYPE abap_bool
      RAISING   zcx_sd_order_not_found.

  PRIVATE SECTION.
    DATA mo_order_reader TYPE REF TO zif_sd_order_reader.

    METHODS has_negative_quantity
      IMPORTING it_items             TYPE tt_order_items
      RETURNING VALUE(rv_has_negative) TYPE abap_bool.
ENDCLASS.

CLASS zcl_sd_order_validator IMPLEMENTATION.
  METHOD constructor.
    mo_order_reader = io_order_reader.
  ENDMETHOD.

  METHOD is_valid.
    DATA(lt_items) = mo_order_reader->read_items( iv_order_id ).
    rv_is_valid = xsdbool( lines( lt_items ) <= gc_max_items
                           AND has_negative_quantity( lt_items ) = abap_false ).
  ENDMETHOD.

  METHOD has_negative_quantity.
    LOOP AT it_items ASSIGNING FIELD-SYMBOL(<ls_item>) WHERE quantity < 0.
      rv_has_negative = abap_true.
      RETURN.
    ENDLOOP.
  ENDMETHOD.
ENDCLASS.
```

## 6. Hard limits (system-enforced)

- Source identifiers (variables, methods, types, attributes): 30
- Selection-screen parameters / select-options: 8
- Transparent tables, lock objects, legacy CDS SQL views: 16
- Authorization objects, number range objects: 10
- Message class: 20; transaction: 20; function group: 26; service binding: 26
- Classes, interfaces, data elements, domains, structures, CDS entities, packages: 30
- Programs / includes: 40
- Customer objects must start with `Y`, `Z`, or a registered `/NAMESPACE/`.

If a pattern exceeds a limit, shorten the `<NAME>` part (e.g. `SALESORDER` → `SORD`) and keep prefix and `<AREA>`.

## 7. Workflow

**Creating names**
1. Check section 0 (existing conventions in the package).
2. Pick `<AREA>` from the package; reuse it for every object in that package.
3. Apply the matching pattern from sections 2–4.
4. Verify the length against section 6.

**Reviewing code** — report each violation as `old → new` with the rule broken:
- Missing or wrong prefix (`lv_` on a table, `lt_` on a structure, `l_` without kind).
- Wrong scope (`lv_` used for a class attribute → `mv_`; `gv_` inside a method → `lv_`).
- Meaningless or unapproved abbreviation (`lv_tmp`, `ls_wa`, `lv_kunnr_x`).
- Boolean without question form (`lv_flag` → `lv_is_blocked`).
- Method not starting with a verb (`order_data( )` → `read_order( )`).
- Object pattern or `<AREA>` inconsistent within the package.

**Renaming**
- Public APIs, DDIC objects, CDS entities, released service bindings, and RFC function modules are contracts: run a where-used check and flag the impact before renaming. Do not rename them unless explicitly asked.
- Rename every declaration and reference in the requested scope in one change.
