---
source: https://moveit.picknik.ai/main/doc/how_to_guides/how_to_generate_api_doxygen_locally.html
---

# 로컬에서 API Doxygen 참조 생성하기[](<how_to_generate_api_doxygen_locally.md#how-to-generate-api-doxygen-reference-locally> "Link to this heading")

Moveit2 저장소의 루트에서 doxygen을 실행합니다.

## 요구 사항[](<how_to_generate_api_doxygen_locally.md#requirements> "Link to this heading")

  * `doxygen` 및 `graphviz` 설치:



    
    
    sudo apt-get install doxygen graphviz
    

## 단계[](<how_to_generate_api_doxygen_locally.md#steps> "Link to this heading")

  * Moveit2 저장소로 이동:



    
    
    cd ~/ws_moveit/src/moveit2
    

  * 원하는 출력 디렉터리 경로로 참조 생성 명령 실행:



    
    
    DOXYGEN_OUTPUT_DIRECTORY=~/docs doxygen
    

  * 브라우저에서 문서 진입점은 index.html이며, 다음 명령으로 접근할 수 있습니다:



    
    
    firefox ~/docs/index.html
    
