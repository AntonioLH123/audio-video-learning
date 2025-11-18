gn gen out/Default2 --args="is_debug=true is_clang=false rtc_include_tests=false treat_warnings_as_errors=false rtc_use_h264=false target_cpu=\"x64\""

gn clean out/Default

ninja -C out/Default

拉流：https://www.str2num.com:8281/xrtcclient/pull?uid=888&streamName=xrtc_web&audio=1&video=1