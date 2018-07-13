
### Fragment生命周期
<img src="http://ws2.sinaimg.cn/large/83029c1egy1ft4x7jbxj8j20kb0nltal.jpg" alt="image">

上图为Fragment与Activity的生命周期的对比
在 Activity 经历 Created() 的过程中， Fragment 经历了 onAttach() ，onCreate() , onCreateView() 以及 onActivityCreated()

#### onAttach
这个时候activity已经传进来了，可以**获得activity传递的值**，就可以进行与activity的通信。

使用getActivity()，前提是这个fragment已经和宿主的activity关联，并且没有脱离他只调用一次。

#### onCreate
1.系统创建Fragment的时候回调他，在他里面实例化一些变量
2.这些变量主要是当你 暂停，停止的时候想要保存的数据
3.如果我们要为fragment启动一个后台线程，可以考虑把代码放置于此
4.参数是 Bundle savedInstance，用于保存 Fragment参数，Fragment也可以重写onSaveInstanceState(Bundele outState)方法保存Fragment状态
5.可以用于 文件保护
6.他只调用一次

#### onCreateView
1.第一次使用的时候fragment会在这个上面绘制fragment 的布局。
2.当系统用到fragment的时候，fragment就要返回他的view，越快越好，所以尽量不要做耗时操作。
3.当前fragment绘制UI布局，可以使用线程更新UI

#### onActivityCreated
1.当Activity的onCreate方法执行完后调用
2.当执行onActivityCreated()的时候，activity的onCreate才刚完成，所以在onActivityCreated()调用之前 activity的onCreate可能还没有完成，所以不能再onCreateView中进行activity有交互的UI操作，UI操作必须要在这里面进行。

#### onStart
和activity一起启动，Fragment启动时调用，此时Fragment可见。

#### onResume
和activity一致，在activity中运行是可见的，Fragment进入前台，可获取焦点时激活。

#### onPause
和activity一致，其他的activity获得焦点，这个仍然可见，第一次调用的时候指的是 用户离开这个fragment(并不是销毁)
通常用于 用户的提交

#### onStop
和activity一致，fragment不可见，可能的情况，activity被stopped或者fragment被移除但被加入到回退栈中，如果是activity的stopped时，fragment仍然是活着的，如果长时间不用也会被移除。

#### onDestroyView
fragment的布局被移除的时候调用，表示fragment销毁相关的UI布局，清楚所有和视图相关的资源。

注意在ViewPager和Fragment中的使用，由于ViewPager的缓存机制，默认每次会加载3页。
当有四个fragment滑动到第四页时，第一页执行onDestroyView()但没有执行onDestroy，他依然和activity关联。当在滑动到第一页的时候又执行了onCreateView。

``` stylus
public void onDestroyView(){
	if(view != null){
		((ViewGroup)view.getParent()).removeView(view);
	}
	super.onDestroyView();
}
```

#### onDestroy
销毁fragment对象和activity类似

#### onDetach
fragment与activity解除关联，脱离activity。


