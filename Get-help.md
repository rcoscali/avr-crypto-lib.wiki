# Get help

You can get help directly from the makefile with the make info command:

`    cohen@mobdevrcs:~/Arduino/avr-crypto-lib$ make info V=  `
    `infos on AVR-Crypto-lib:  `
      `block ciphers:  `
         `AES AES_FASTER AES_C CAMELLIA CAMELLIA_C CAST5 CAST6 CSCIPHER_SMALL_C CSCIPHER_TINY CSCIPHER_TINY_C DES KHAZAD_SMALL_C NOEKEON NOEKEON_C PRESENT RC5 RC6 SEED SEED_C SERPENT_BITSLICE SERPENT_ASM_BITSLICE SERPENT_ASM_FAST SERPENT_ASM_SMALL SERPENT_C SHACAL1ENC SHACAL2ENC SKIPJACK SKIPJACK_NESSIE SKIPJACK_NOFIX TDES THREEFISH THREEFISH_C THREEFISH_SMALL XTEA XTEA_C XTEA_ASM  `
      `stream ciphers:  `
         `A51 ARCFOUR ARCFOUR_C GRAIN MICKEY128 MUGI_C RABBIT_C RABBIT_ESTREAM_C SALSA20_C TRIVIUM  `
      `hash functions:  `
         `BLAKE_C BMW BMW_C BMW_TINY BMW_TINY_SEPERATE CUBEHASH_C ECHO_C GROESTL_C JH_SIMPLE_SMALL_C JH_SIMPLE_SPEED_C KECCAK_ASM KECCAK_C MD5 MD5_C SHA1 SHA1_C SHA256 SHA256_C SHA2_C SHABAL SHABAL_C SKEIN SKEIN_C TWISTER TWISTER_C WHIRLPOOL_0_FAST_C WHIRLPOOL_FAST_C WHIRLPOOL_SMALL_C WHIRLPOOL_T_FAST_C WHIRLPOOL_T_SMALL_C  `
      `MAC functions:  `
         `HMAC-MD5 HMAC-SHA1 HMAC-SHA256 OMAC_NOEKEON OMAC_NOEKEON_C  `
      `PRNG functions:  `
         `ENTROPIUM  `
      `signature functions:  `
         `DSA ECDSA MQQ160-SIGN MQQ160-SIGN_C RSAES_PKCS1V15  `
      `public key ciphers:  `
         `RSAES_OAEP  `
      `encodings:  `
         `BASE64  `
      `auxiliary functions:  `
         `BIGINT UBI UBI_C  `
     `targets:  `
      `all                - all algorithm cores  `
      `cores              - all algorithm cores  `
      `listings           - all algorithm core listings  `
      `tests              - all algorithm test programs  `
      `size               - all algorithm size statistics  `
      `blockciphers       - all blockcipher cores  `
      `streamciphers      - all streamcipher cores  `
      `hashes             - all hash cores  `
      `macs               - all MAC cores  `
      `prngs              - all PRNG cores  `
      `all_testrun        - testrun all algorithms  `
      `hash_size          - measure size of all hash functions  `
      `hash_speed         - measure performance of all hash functions  `
      `blockcipher_size   - measure size of all blockciphers  `
      `blockcipher_speed  - measure performance of all blockciphers  `
      `docu               - build doxygen documentation  `
      `clean              - remove a lot of builded files  `
      `depclean           - also remove dependency files  `
      `*_TESTBIN          - build test program  `
      `*_TESTRUN          - run nessie test  `
      `*_OBJ              - build algorithm core  `
      `*_FLASH            - flash test program  `
      `*_LIST             - build assembler listing  `
    `cohen@mobdevrcs:~/Arduino/avr-crypto-lib$  `

I also added a way to debug rules commands. In order to display rules commands add an empty V variable as in:

`cohen@mobdevrcs:~/Arduino/avr-crypto-lib$ make hash_size V=`
`mkdir -p size_log/nano/`
`avr-size bin/nano/blake_c/blake_small.o bin/nano/blake_c/blake_large.o bin/nano/blake_c/blake_common.o bin/nano/blake_c/memxor.o  >  size_log/nano/blake_c.size`