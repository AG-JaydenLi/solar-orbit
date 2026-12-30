# 背景星空的来源

- `stars.bin`：耶鲁亮星表第 5 版（Hoffleit & Warren 1991），9096 颗恒星的位置（J2000）、视星等与色指数。http://tdc-www.harvard.edu/catalogs/bsc5.html
- `milky-way-4k.webp`、`milky-way-2k.webp`：NASA/Goddard Space Flight Center Scientific Visualization Studio，Deep Star Maps 2020（公有领域）；Gaia DR2: ESA/Gaia/DPAC。经亮度曲线、去噪、轻微模糊并转换为 WebP。https://svs.gsfc.nasa.gov/4851
- `constellations.json`：星座连线取自 d3-celestial（BSD 3-Clause），加中文名。https://github.com/ofrohn/d3-celestial

由 `scripts/prepare-sky.mjs` 生成，校验值见 `manifest.json`。

## d3-celestial license

```
Copyright (c) 2015, Olaf Frohn
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
