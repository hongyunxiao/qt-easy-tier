add_qtet_library(qtet_config
    NetworkConf.cpp
    NetworkConfToml.cpp
    ConfigValidator.cpp
    ConfigUrlCodec.cpp
    ConfigUrlCodec.h
    ConfigPayloadBuilder.cpp
    ConfigPayloadBuilder.h
    X25519KeyHelper.cpp
    X25519KeyHelper.h
)
target_link_libraries(qtet_config PUBLIC Qt6::Core qtet_log OpenSSL::Crypto)
if(WIN32)
    # Windows 静态 OpenSSL (libcrypto.a) 的随机源依赖 bcrypt (BCryptGenRandom) 等系统库
    target_link_libraries(qtet_config PUBLIC bcrypt crypt32 ws2_32)
endif()
