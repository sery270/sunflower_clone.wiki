# 개념


# Sunflower의 Navigation :: **nav_garden.xml 의 구조**
## 1. nav_garden.xml 의 구조

### navigation (res type)

nav_garden.xml (file name)

### layout

fragment_gallery.xml

fragment_plant_detail.xml

fragment_view_pager.xml

```xml
<!-- nav_garden.xml 의 구조>
<navigation ... >

	<fragment 
		android:id="@+id/view_pager_fragment"
		...
		tools:layout="@layout/fragment_view_pager">

		<action 
		android:id="@+id/action_view_pager_fragment_to_plant_detail_fragment"
		... />

	</fragment>

	...

</navigation>
```

## 2. 3개의 fragment는 navigation에 종속됩니다.

navigation에 fragment 태그가 있고, 각 화면은 해당 태그 내부에 삽입하는 식입니다. 

그리고, 각 fragment의 kt와 각 화면은 inflate 가 아니라, databinding 됩니다. 

[[Androidx.Databinding] 알아보기 ](https://github.com/sery270/sunflower_clone/wiki/%5BAndroidx.Databinding%5D)

## 3. 3개의 fragment의 UI는 별도의 layout과 매핑됩니다. (fg 태그의 layout 속성)

view_pager_fragment (fragment) ← fragment_view_pager.xml (layout) 

gallery_fragment ← fragment_gallery.xml

plant_detail_fragment ← fragment_plant_detail.xml

~~_fragment 라는 id 를 가진 fragment는, fragment 태그와 각 fragment 화면에 해당하는 layout 파일로 구성되는 것입니다. 

## 4. 3개의 fragment kt는 각 layout과 매핑됩니다. (binding)

### //data binding vs inflate

binding adapter 라는 파일 생성 > annotation 

## 5. 3개의 fragment는 fragment 태그 내부에, action 이라는 태그를 가집니다.

### //action 이란?

[action 태그](https://www.notion.so/action-69f78bc08a3f4993bd19304c6a04fd78)

## +그렇다면 생성 방법은?

...

1. navigation 정의 

    구성할 화면 정의 (fragment)

    화면 간 이동 정의 (action)

2. 각 화면에 대한 UI 작업 (layout)

...

# 참고
[Androidx.Navigation 라이브러리 공식문서](https://developer.android.com/jetpack/androidx/releases/navigation?hl=ko#2.3.0)

