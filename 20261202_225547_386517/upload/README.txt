Wuthering Waves diagnostic bundle
Run folder: 20261202_225547_386517
Archive: 20261202_225547_386517.tar.zst
Archive format: tar.zst
Parts: 20261202_225547_386517.part000, 20261202_225547_386517.part001, ...
Each part is at most 45 MiB (below 50 MB).
Verify parts with: sha256sum -c SHA256SUMS
Reassemble with: cat 20261202_225547_386517.part* > 20261202_225547_386517.archive
Extract .tar.zst with: tar -I zstd -xf 20261202_225547_386517.archive
Extract .tar.gz with: tar -xzf 20261202_225547_386517.archive
