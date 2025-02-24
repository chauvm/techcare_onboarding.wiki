## Installing Rust
https://www.rust-lang.org/tools/install.

```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Add `cargo` to your PATH.

```
. "$HOME/.cargo/env"
```

## Set up MuopDB
Clone https://github.com/hicder/muopdb.
Follow instructions in README.md.
For Mac users, use `/Users/username/` instead of /mnt`.

## Make requests

Run MuopDB for macOS:

```
cargo build --release
mkdir -p /Users/someuser/indices
mkdir -p /Users/someuser/data

cd target/release
RUST_LOG=info ./index_server --node-id 0 --index-config-path /Users/someuser/indices --index-data-path /Users/someuser/data --port 9002
```

Go to Google AI Studio to get an API key. Use a text embedding model to get the embedding of any text.

```
curl "https://generativelanguage.googleapis.com/v1beta/models/text-embedding-004:embedContent?key=<API_KEY_HERE>" \
-H 'Content-Type: application/json' \
-d '{
  "model": "models/text-embedding-004",
  "content": {
    "parts": [
      {
        "text": "Câu chuyện Hoa hậu và Thần beast kể về một người đàn ông tự tin tên Gaston, sống trong một ngôi làng nhỏ. Một ngày nọ, anh ta gặp một con quái vật (Beast) trong rừng và bị thương nặng.
Để cứu mạng mình, Gaston buộc phải chạy vào nhà của một cô gái trẻ tên Belle. Belle là một cô gái thông minh, yêu đọc sách và muốn trở thành phu nhân của một người đàn ông tốt bụng.
Gaston và Belle gặp nhau trong phòng khách của ngôi nhà, nhưng Gaston không thể thuyết phục Belle về bản thân mình. Sau đó, Gaston quyết định đến thăm lại Belle để tìm kiếm sự giúp đỡ từ các thầy thuốc.
Trong khi đó, một người phụ nữ xinh đẹp tên Mrs. Potts (mẹ của ông) đã gặp Belle và tiết lộ rằng Beast không phải là một con quái vật thực sự, mà chỉ là một người đàn ông bị ma thuật.
Belle quyết định giúp đỡ Beast bằng cách nấu cho anh ta bữa ăn và chăm sóc anh ta. Trong khi đó, Gaston đang đi tìm kiếm sự giúp đỡ từ các thầy thuốc, ông đã gặp một cô gái xinh đẹp tên LeFou.
Cuối cùng, Belle và Beast phát hiện ra tình yêu thực sự của nhau và quyết định kết hôn. Tuy nhiên, Gaston và LeFou đã cố gắng ngăn cản họ. Trong cuộc chiến đấu cuối cùng, Belle đã đánh bại Gaston và cứu Beast khỏi ma thuật.
Sau khi giải mã ma thuật, Beast trở thành một người đàn ông thật sự và kết hôn với Belle. Họ sống hạnh phúc cùng nhau trong ngôi nhà độc lập của Belle."
      }
    ]
  }
}'
```