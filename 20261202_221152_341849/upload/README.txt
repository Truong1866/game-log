Wuthering Waves diagnostic bundle
Run folder: 20261202_221152_341849
Archive: 20261202_221152_341849.tar.zst
Archive format: tar.zst
Parts: 20261202_221152_341849.part000, 20261202_221152_341849.part001, ...
Each part is at most 45 MiB (below 50 MB).
Verify parts with: sha256sum -c SHA256SUMS
Reassemble with: cat 20261202_221152_341849.part* > 20261202_221152_341849.archive
Extract .tar.zst with: tar -I zstd -xf 20261202_221152_341849.archive
Extract .tar.gz with: tar -xzf 20261202_221152_341849.archive
