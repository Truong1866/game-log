Wuthering Waves diagnostic bundle
Run folder: 20261202_214317_324205
Archive: 20261202_214317_324205.tar.zst
Archive format: tar.zst
Parts: 20261202_214317_324205.part000, 20261202_214317_324205.part001, ...
Each part is at most 45 MiB (below 50 MB).
Verify parts with: sha256sum -c SHA256SUMS
Reassemble with: cat 20261202_214317_324205.part* > 20261202_214317_324205.archive
Extract .tar.zst with: tar -I zstd -xf 20261202_214317_324205.archive
Extract .tar.gz with: tar -xzf 20261202_214317_324205.archive
