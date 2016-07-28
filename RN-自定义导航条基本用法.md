自定义导航条有以下几个属性
propTypes: {
    //右侧item，默认没有
    rightItem: PropTypes.func,
    //是否有中间item，默认title
    middleView: PropTypes.func,
    //左侧item，默认没有
    leftItem: PropTypes.func,
    //nav标题，当设置了middleView后，此标题无效
    title: PropTypes.string,
    //返回方法，
    popFunc: PropTypes.func,
    //导航，必须传
    nav:PropTypes.Object,
  }
有左中右三个自定义view的接口，当外面不设置的时候会有默认，但是左边的这个item的图片我没传上来，是一个向左的尖头，
popFunc 是点击默认的左侧返回按钮后的回调方法，比如我这边工程中点击退出登陆的时候会清除一些登陆信息等，
nav 就是导航，刚开始摸索，导航也就一步步的传进去


用法：
<NavHeader
          nav={this.props.nav}
          title={"任务"}
          middleView={this._getSegment.bind(this)}
          rightItem={this._getSearchView.bind(this)}
          leftItem={this._getExitView.bind(this)}
          />

_getSegment(),_getSearchView() 等这些方法会返回一个view给NavHeader的属性，在这就不写给属性赋值了

