<!--
Licensed to the Apache Software Foundation (ASF) under one
or more contributor license agreements.  See the NOTICE file
distributed with this work for additional information
regarding copyright ownership.  The ASF licenses this file
to you under the Apache License, Version 2.0 (the
"License"); you may not use this file except in compliance
with the License.  You may obtain a copy of the License at

  http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing,
software distributed under the License is distributed on an
"AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
KIND, either express or implied.  See the License for the
specific language governing permissions and limitations
under the License.
-->

# Variant 开源标准规范导读

Variant 的两份开源标准规范目前由 Apache Parquet Format 仓库维护，而不是单独存在于 Spark、Paimon 或 Iceberg 仓库中：

| 规范 | 上游地址 |
| --- | --- |
| Variant Binary Encoding | <https://github.com/apache/parquet-format/blob/master/VariantEncoding.md> |
| Variant Shredding | <https://github.com/apache/parquet-format/blob/master/VariantShredding.md> |

本文档目录保存了 [apache/parquet-format](https://github.com/apache/parquet-format) 在提交
`c71c5eff3c6c9a1ce9352b83693bc589cf299b74`（2026-12-14）时的两份规范原文：

- [VariantEncoding.md](VariantEncoding.md)：Variant 二进制编码格式（未 shred 的通用格式）。
- [VariantShredding.md](VariantShredding.md)：把 Variant 字段拆成带类型的 Parquet 子列的 shredding 规范。

## VariantEncoding.md 要点

- Variant 表示 primitive、array 或 object 三种形态。Parquet 中用一个带 `VARIANT(1)` 逻辑类型的 group
  表示，包含两个 `binary` 字段：`required` 的 `metadata` 和 `value`（shredding 时 `value` 可为
  `optional`，并增加 `typed_value`）。
- `metadata` 是字符串字典：1 字节 header（4 位版本号固定为 1、1 位 `sorted_strings`、2 位
  `offset_size_minus_one`、1 位保留位），随后是 `dictionary_size`、`dictionary_size + 1` 个
  little-endian 偏移量以及 UTF-8 拼接的字典字符串。
- `value` 首字节拆成 2 位 `basic_type` 和 6 位 `value_header`：
  - `0` Primitive：`value_header` 是 primitive type id（0–20，含 null、boolean、int8–int64、
    double、decimal4/8/16、date、timestamp、timestampntz、float、binary、string、time、
    timestamptz/timestampntz 纳秒、uuid）。
  - `1` Short string：字符串长度小于 64 字节时把长度折进 header。
  - `2` Object：header 描述 `field_id` / `field_offset` 字节数及 `is_large`；`field_id` 指向
    metadata 字典，且必须按字段名的 UTF-8 字节序升序排列；字段值本身可任意排列，偏移量不一定单调。
  - `3` Array：header 描述 `field_offset` 字节数和 `is_large`，后接 `num_elements + 1` 个偏移量和各元素值。
- 所有字符串必须是 UTF-8；object 字段名大小写敏感且不可重复；decimal 的 unscaled value 使用
  little-endian，与 Parquet `DECIMAL` 的 big-endian 编码不同。

## VariantShredding.md 要点

- Shredding 将 Variant 中常查的字段提取为 `typed_value` 带类型子列，以利用 Parquet 列式编码、
  统计信息跳过和列裁剪；顶层仍保留 `metadata`，且所有 `value` 共享同一份 `metadata`。
- 每个值由可选 `value`（未 shred 的 Variant 字节）和可选 `typed_value`（匹配的带类型值）共同表达。
  两者组合语义：都为 null 表示缺失（对象字段）；仅 `value` 非空表示任意类型；仅 `typed_value`
  非空表示匹配 shredded 类型；两者都非空仅允许“部分 shred 的 object”。
- Shredded 类型与 Parquet 类型一一对应；数组使用标准 3 层 LIST，元素是 `required` group，内部
  仍用 `value` / `typed_value`；对象使用 group，每个 shredded 字段是 `required` group，包含
  可选 `value` 和 `typed_value`。
- 读取端必须按规范递归重建完整 Variant；写入端禁止同时写 `value` 和 shredded 字段，也禁止对非
  object 写非空 `typed_value` 等非法组合。
- 当 `typed_value` 所在 `value` 全为 null 时可用其列统计做 file/row group/page 级数据跳过；
  shredding 是可选能力，不同文件可拥有互不兼容的 shredding schema，旧文件可只有
  `value` + `metadata`。

## 与 Paimon 实现对应

- 读写与编码工具：`paimon-common/src/main/java/org/apache/paimon/data/variant/`
  - `VariantMetadataUtils.java`、`GenericVariantBuilder.java`：metadata 字典与 Variant 值编解码。
  - `BaseVariantReader.java`、`VariantGet.java`：路径解析与字段提取。
  - `VariantShreddingWriter.java`、`VariantShreddingWritePlan.java`、
    `PaimonShreddingUtils.java`：shredding 写入与重建。
  - `InferVariantShreddingSchema.java`、`VariantShreddingInferenceSession.java`：shredding schema 推断。
- 格式接入：`paimon-common/src/main/java/org/apache/paimon/format/variant/`。
- 用户文档：[Variant Storage](../../docs/multimodal-table/variant.mdx)。
